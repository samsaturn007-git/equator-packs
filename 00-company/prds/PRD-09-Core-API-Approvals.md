# PRD-09 — Core API & Approvals Service (the hub)

| Field | Value |
|---|---|
| Document | PRD-09 v1.0 |
| Requirement IDs | API-01..12 (new series) |
| Priority | P0 — every other service calls this |
| Depends on | PRD-01 (DB, auth, events) |
| Blocks | PRD-02 (approval delivery), PRD-03 (agent inbound, decisions), PRD-05 (every screen) |

---

## 1. Purpose

`apps/core-api` (NestJS) is the single hub that owns: authentication, tenant registry, the **Approvals state machine** (the one source of truth DSH-03 demands), conversation records, agent routing (Gateway → Hermes and back), settings/autonomy policies, onboarding state, usage summaries, and the realtime stream. The WA Gateway owns Meta I/O; Hermes owns reasoning; connectors own external systems — **core-api owns state and decisions**.

## 2. Service responsibilities & boundaries

| Owns | Does NOT own |
|---|---|
| Auth (OTP → JWT), sessions, roles | Meta I/O (Gateway), LLM calls (Router) |
| Tenants, users, onboarding progress | Vector/graph queries (Retrieval API) |
| Approvals lifecycle + race-safety | Tool execution (Guardrail → connectors) |
| Conversations & messages records | Scheduling execution (scheduler workers) |
| Autonomy policy table (read/write; Guardrail reads) | Metering aggregation (PRD-07 worker) |
| SSE stream to dashboard | |

## 3. API catalog (v1, JSON, JWT-bearer unless noted)

All routes tenant-scoped via JWT claim `tid` (owner app) or explicit `tenant_id` + service auth (internal callers use mTLS/service tokens — API-01). Errors follow one envelope: `{error: {code, message, retriable, details?}}` (API-02). Idempotency: mutating endpoints accept `Idempotency-Key` header, deduped 24h in Redis (API-03).

### 3.1 Auth (public)
```
POST /v1/auth/otp        {phone}                    → 204 (WhatsApp OTP via Gateway, authentication template)
POST /v1/auth/verify     {phone, code}              → {access_jwt (15m), refresh_jwt (30d), tenant}
POST /v1/auth/refresh    {refresh_jwt}              → new pair (rotation; reuse detection revokes family)
```
Rate limits: 3 OTP/phone/hour, 5 verify attempts/code (API-04).

### 3.2 Tenants & onboarding
```
GET/PATCH /v1/tenant/profile                        → business basics, tone, locale, hours
POST /v1/onboarding/step   {step, data}             → persists wizard progress (resumable)
GET  /v1/onboarding/state                           → current step + completion map
GET  /v1/onboarding/coverage                        → KNW-10 report (proxied from ingestion)
POST /v1/tenant/pause | /resume                     → kill-switch surface (calls Provisioner; audited)
```

### 3.3 Agent routing (internal — Gateway/Hermes/Guardrail callers)
```
POST /v1/agent/inbound     {tenant_id, conversation_id, message}     ← Gateway (customer msg)
POST /v1/agent/owner-query {tenant_id, text, source: text|voice}     ← Gateway (owner free-text/voice)
POST /v1/agent/outbound    {tenant_id, conversation_id, draft|send}  ← Hermes via Guardrail
```
`/inbound` behavior (API-05): persist message → check thread mute flag (takeover) → check tenant status (paused ⇒ store only + owner unattended-count) → dispatch to tenant runtime with a `task_id` → 202. Timeout watchdog: if no agent draft within 60s, emit alert + auto-escalate to owner with raw message (the <2 min promise degrades to "human sees it", never silence).

### 3.4 Approvals — the state machine (API-06..08)

```
GET  /v1/approvals?status=pending&kind=…            → paginated cards
POST /v1/approvals/{id}/decide  {action: approve|reject, edit_text?, via: whatsapp|dashboard}
GET  /v1/approvals/{id}
```

State machine (API-06):

```
PENDING ──approve──────────► APPROVED ──execute ok──► EXECUTED
   │  └──approve+edit_text─► EDITED  ──execute ok──► EXECUTED
   ├──reject───────────────► REJECTED (reason chip stored; agent informed)
   ├──4h no decision───────► EXPIRED  (re-notify owner once at 1h; after expiry
   │                                   agent may re-propose with fresh context)
   └──execution fails──────► FAILED   (structured error to activity feed; retriable per CON-02)
```

Race-safety (API-07 — implements DSH-03): `decide` runs `UPDATE approvals SET status=… WHERE id=$1 AND status='PENDING'` — a 0-row update returns `409 {code: ALREADY_DECIDED, decided_via, decided_at}`; both surfaces render "already handled". First decision wins, always, regardless of surface.

Side effects (API-08, transactional outbox): decision row + `action.decided` event + (if approved/edited) execution dispatch to Guardrail + edit captured for FBK-02 + SSE push + WhatsApp card update (edit message → "✓ Approved") — all via outbox pattern so no state/event drift.

### 3.5 Conversations
```
GET  /v1/conversations?channel=customer&filter=escalated
GET  /v1/conversations/{id}/messages?cursor=
POST /v1/conversations/{id}/takeover                → sets mute flag (agent silent on thread)
POST /v1/conversations/{id}/resume
POST /v1/conversations/{id}/reply {text}            → owner/staff manual reply via Gateway
```

### 3.6 Settings & autonomy (API-09)
```
GET/PATCH /v1/settings/autonomy                     → per task-type AUTO|APPROVE (validates HRM-12
                                                      eligibility server-side; ineligible flips → 403)
GET/PATCH /v1/settings/general                      → quiet hours, escalation sensitivity, language
```
Guardrail Engine reads this table (cached 30s, invalidated on write). Every change audited.

### 3.7 Usage & stream
```
GET /v1/usage/summary?month=                        → ₹ by category, projection, allowance (from metering_daily)
GET /v1/stream                                      → SSE: approval.created|decided, activity.new,
                                                      escalation.new, tenant.status  (Last-Event-ID resume)
```
SSE fan-out via Redis pub/sub per tenant channel (API-10).

## 4. Cross-cutting requirements

- **API-01:** internal endpoints require service identity (token per service from Infisical; mTLS Month 4) — a leaked owner JWT can never call `/v1/agent/*`.
- **API-11:** OpenAPI 3.1 spec generated from code (NestJS decorators + zod); published artifact; dashboard + Gateway generate typed clients from it — the spec is the contract, drift fails CI.
- **API-12:** p95 < 150ms for reads, < 400ms for decide (excluding downstream execution); load test at 50 rps mixed before Week 16.

## 5. Development plan

| Week | Deliverables |
|---|---|
| 2 | NestJS scaffold, error envelope, OpenAPI pipeline, auth OTP/verify/refresh against Gateway stub |
| 3 | Tenant profile + onboarding state endpoints |
| 4 | Conversations + messages + manual reply (admin concierge depends on this) |
| 5 | Takeover/resume + escalation filters |
| 6 | Approvals CRUD + state machine + expiry worker (used by concierge in same shape) |
| 7 | SSE stream + Redis fan-out |
| 9 | `/v1/agent/inbound` + runtime dispatch + 60s watchdog |
| 10 | `decide` transactional outbox: event + Guardrail dispatch + WhatsApp card update + edit capture |
| 11 | Autonomy settings + eligibility validation + Guardrail cache invalidation |
| 12 | Usage summary from metering; pause/resume wiring to Provisioner |
| 14 | Typed client generation consumed by dashboard + Gateway; contract tests in CI |
| 15–16 | Race tests (concurrent decide from both surfaces ×1000), load test, p95 verification |

## 6. Acceptance criteria (P0)

- [ ] 1,000 concurrent double-decisions produce exactly 1,000 single executions and 1,000 clean 409s (automated race test).
- [ ] Approval decided on either surface updates the other < 2s (SSE + WhatsApp card edit).
- [ ] Expired approvals never execute, even if a stale decide arrives after expiry.
- [ ] `/v1/agent/inbound` watchdog: killing the runtime mid-task still results in owner notification < 90s.
- [ ] Owner JWT for tenant B rejected on every internal route and every tenant-A resource (extends isolation suite).
- [ ] OpenAPI spec drift fails CI; dashboard builds only from generated client.
- [ ] Outbox guarantees: crash between DB commit and event emit is recovered on restart with no lost/duplicate decisions.

## 7. Risks

| Risk | Mitigation |
|---|---|
| Hub becomes a bottleneck | Stateless service, DB-bound; read caching; load test gate; split later along module seams (NestJS modules already bounded) |
| Outbox complexity | Standard pattern (outbox table + poller); covered by crash-recovery test |
| Expiry vs owner sleep hours | Quiet-hours aware: expiry clock pauses during tenant quiet hours; escalations still ping |
