# PRD-06 — Connectors & Execution Layer (the hands): Typed Tools, Zoho, Tally, Scheduler, Razorpay

| Field | Value |
|---|---|
| Document | PRD-06 v1.0 |
| Requirement IDs | CON-01..08 |
| Priority | P0 (tool contract, hero tool set, scheduler, Razorpay skeleton) · P1 (Zoho prod, Tally bridge) |
| Depends on | PRD-01, PRD-03 (Guardrail Engine sits in front of every tool) |

---

## 1. Purpose

Give agents **hands**: every real-world action is a typed tool with schema-validated input, idempotency, dry-run, and normalized results — exposed to Hermes via MCP/HTTP manifests, always intercepted by the Guardrail Engine. Plus the connector services behind the tools (WhatsApp via PRD-02, Zoho Tier-A, Tally Tier-B, CSV Tier-C), the durable scheduler, and Razorpay for Equator's own billing.

## 2. Typed tool contract (CON-01..02) — the universal shape

Every tool in `packages/tool-contracts/` defines:

```jsonc
{
  "name": "crm.get_outstanding_balance",
  "class": "read",                       // read | write_draft | write_execute | money | brand
  "input_schema": { /* JSON Schema, strict, additionalProperties:false */ },
  "output_schema": { /* normalized result */ },
  "idempotency": "required_for_writes",  // caller supplies key; connector dedupes
  "dry_run": true,                       // every write supports validate-only
  "default_policy": "AUTO|APPROVE|BLOCK" // seed for Guardrail policy table
}
```

Rules:

- **CON-02 (P0):** all writes carry an idempotency key (UUID from the proposing task); retries with exponential backoff (3 attempts, jitter); failures return **structured errors the agent can reason about** (`{code: "TALLY_BRIDGE_OFFLINE", retriable: true, human: "Tally bridge offline — draft saved, will retry"}`) — never silent, never stack traces.
- Tool `class` drives guardrail defaults: `money`/`brand`/`write_execute` → APPROVE at launch; `read` → AUTO; `write_draft` → AUTO (drafts are safe by construction).
- Every execution emits `action.executed|action.failed` with external result IDs.

### 2.1 Tool manifest v1 — hero agent set (CON-01, P0)

| Tool | Class | Backed by |
|---|---|---|
| `whatsapp.send_session_message` | brand (APPROVE) | PRD-02 Gateway |
| `whatsapp.send_template` | brand (APPROVE) | PRD-02 Gateway |
| `catalog.lookup` | read (AUTO) | Retrieval API / Postgres catalogue |
| `crm.get_customer` | read (AUTO) | Postgres (MVP-internal CRM) → Zoho later |
| `crm.get_outstanding_balance` | read (AUTO) | Zoho Books / Tally (P1); Postgres stub in MVP |
| `crm.update_lead` | write_execute (APPROVE) | Zoho (P1) |
| `scheduler.schedule` | write_draft (AUTO) | §4 scheduler |
| `escalate.to_owner` | read-ish (AUTO) | PRD-02 escalation flow |

Content-agent set (P1, Phase 2): `instagram.publish_post`, `instagram.schedule_reel`, `reviews.reply`, `tally.create_invoice_draft`.

## 3. Connector tiers

### 3.1 Tier A — Zoho first (CON-03: P0 spike/design, P1 production)

- OAuth2 per tenant (authorization-code flow launched from the wizard; refresh tokens in Infisical `/tenants/{id}/zoho`; auto-refresh worker).
- Scopes: `ZohoCRM.modules.{contacts,leads,deals}.READ/WRITE`, `ZohoBooks.invoices.READ`, `ZohoBooks.contacts.READ` (start minimal, expand per pack).
- Sync: webhook subscriptions (CRM notifications API) → ingestion pipeline (PRD-04) → knowledge layer; poll fallback 15-min.
- Actions: typed tools mapped to REST (`crm.update_lead` → Zoho Leads PUT); India DC (`zoho.in`) endpoints; per-tenant rate budgets under Zoho API limits.
- Week-13 spike delivers a one-page decision record: direct REST vs Zoho's MCP endpoints.

### 3.2 Tier B — Tally (CON-04..05: design P0, build P1)

- **Buy over build** (Foundation §3.5): evaluate managed connectors/partners first; if building, the **Tally Bridge** is a small Windows service (installer < 10MB) installed beside TallyPrime that: speaks Tally XML over its HTTP port (default 9000) / ODBC locally, maintains an **outbound-only TLS tunnel** (WebSocket) to our Tally Middleware, authenticates with a tenant-scoped key, and buffers when offline.
- Middleware translates JSON tool calls ↔ Tally XML (Export: Ledger Vouchers, Outstanding; Import: Sales Voucher **draft**).
- Hero flows (P1): read outstanding balance ("Sharma ji ka kitna baaki hai?" demo), draft sales invoice for one-tap approval, daily sales summary sync. **Writes are drafts-only at launch** — the guardrail policy hard-codes `tally.*` write class = APPROVE regardless of tenant settings.
- MVP deliverable: interface spec + middleware stub + partner/vendor decision (ADR-007); at least one design partner on Tally-on-Cloud as pathfinder if timelines allow.

### 3.3 Tier C — micro / no API (CON-06, P1)

Guided CSV import/export templates in onboarding; default play = gentle migration onto Zoho during onboarding; photo-of-register extraction is P2; RPA explicitly out of MVP.

## 4. Scheduler (CON-07, P0)

Durable, tenant-scoped scheduler for timed sends, follow-ups, "we miss you" sequences, review requests, daily reports. **Postgres-backed queue for MVP** (`scheduled_jobs` + `SELECT … FOR UPDATE SKIP LOCKED` worker, at-least-once + idempotency keys); Temporal spike in Phase 0 (shared ADR-006 with ingestion) — adopt in Phase 2 if workflow complexity earns it. Not Hermes cron: Hermes cron stays per-tenant convenience only. Requirements: jobs pausable by kill switch (HRM-13 cancels/holds tenant jobs), every fire emits an event, misfire policy = run-once-late with alert if > 15 min late, quiet-hours aware (PRD-05 settings).

## 5. Payments — Razorpay (CON-08, P0 skeleton)

For **Equator's own billing** (tenant-side payment links are P2): Razorpay account + KYC in Week 1 (lead time); Subscriptions API for platform fee per plan; usage overage as monthly invoice line from `metering_daily`; webhooks (`subscription.charged`, `payment.failed`) → billing status on tenant → dunning banner in dashboard. MVP scope: create subscription, record payments, show status + invoices in Usage screen (P1 for self-serve card management). Design partners may be on manual invoicing during MVP — but the metering→invoice pipeline must be real by Week 16 so usage numbers are trusted.

## 6. Development plan

| Week | Deliverables |
|---|---|
| 9 | Tool-contract package: JSON Schemas + codegen (TS types + Python models); manifest loader in Guardrail Engine |
| 10 | `whatsapp.*` + `catalog.lookup` + `escalate.to_owner` live end-to-end through guardrails |
| 11 | Scheduler v1 (Postgres queue, worker, kill-switch hold, events); `scheduler.schedule` tool |
| 12 | `crm.get_customer` / `crm.get_outstanding_balance` stubs on internal Postgres CRM (seeded from ingestion) |
| 13 | Zoho spike: OAuth flow from wizard on a sandbox org, contact read + lead update, decision record |
| 14 | Razorpay: subscriptions skeleton + webhooks + billing status; metering→invoice line generator (dry run) |
| 15 | Tally: interface spec + middleware stub + ADR-007 (buy/partner/build); dry-run mode across all write tools verified |
| 16 | **MVP gate:** 100-call chaos test — kill connectors mid-call, assert ≥95% succeed-or-fail-safely (no silent failures), idempotent retries proven |

## 7. Acceptance criteria (P0)

- [ ] Malformed tool args are rejected by schema validation before any side effect (fuzz test).
- [ ] Replaying a write with the same idempotency key produces exactly one external effect.
- [ ] Killing a connector mid-request yields a structured retriable error surfaced to the agent and the activity feed — zero silent failures in the chaos test.
- [ ] Scheduler: PAUSE tenant → zero jobs fire; RESUME → held jobs execute or expire per policy.
- [ ] Every tool execution appears in audit + activity feed with external IDs.
- [ ] Metering table produces a correct draft invoice line for a seeded month of usage.

## 8. Risks

| Risk | Mitigation |
|---|---|
| Tally environment variability (versions, LAN, ports) | Buy/partner bias; drafts-only writes; Tally-on-Cloud pathfinder; bridge buffers offline |
| Zoho rate limits / DC differences | zoho.in endpoints, per-tenant budgets, webhook-first sync |
| Scheduler duplicate fires | Idempotency keys end-to-end + at-least-once semantics documented for every job kind |
| Razorpay KYC delay | Apply Week 1; manual invoicing fallback for design partners |
