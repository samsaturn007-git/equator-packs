# PRD-03 — Hermes Agent Runtime, Model Router & Guardrail Engine (the body + brain)

| Field | Value |
|---|---|
| Document | PRD-03 v1.0 |
| Requirement IDs | HRM-01..14 |
| Priority | P0 |
| Depends on | PRD-01 (infra/tenancy), PRD-02 (approval delivery), PRD-04 (Retrieval API), PRD-07 (eval gate) |
| Blocks | PRD-05 (approvals/settings APIs), PRD-06 (tool interception) |

---

## 1. Purpose

Wrap Hermes Agent (open-source, MIT, Nous Research — **preview-grade**) into a hardened, per-tenant runtime; put a Model Router in front of every LLM call so Claude handles judgment and cheap models handle volume; and intercept every tool call with a Guardrail/Approval Engine so nothing sensitive executes without a human. This trio is simultaneously the product's brain, its safety system, and its margin protection.

**Posture (from Foundation §3.4):** Hermes is a component we wrap, not a product we expose. Never show customers its TUI, web UI, or built-in gateways. Our value is everything around it.

## 2. Scope

**In (MVP):** containerized pinned Hermes per tenant; Tenant Provisioner; Model Router (Claude Sonnet + Haiku, OpenAI-compatible); per-call metering; per-tenant budgets + loop detection; Guardrail Engine with AUTO/APPROVE/BLOCK policies; graduated-autonomy counters; kill switch (3 surfaces); immutable audit; one hero agent (Support/Conversation) per tenant designed for multi-agent later (HRM-05).

**Out (Phase 2+):** Content/Sales/Reviews/Finance agents (design hooks only), tenant-learned-skill promotion pipeline (quarantine only in MVP — HRM-06), self-hosted open model in the router (Haiku is the cheap tier first), k8s TenantRuntime operator.

## 3. Runtime architecture

```
                        ┌──────────────────────────────────────────┐
core-api /v1/agent/*  → │ TENANT PROVISIONER (service)             │
                        │ create / suspend / snapshot / destroy    │
                        └──────────────┬───────────────────────────┘
                                       │ docker API
      ┌────────────────────────────────▼──────────────────────────────┐
      │ tenant-runtime-{tenant_id}  (one container per tenant)        │
      │ Hermes headless · volume: /data {memory, skills, config}      │
      │ NO internET egress (docker network: internal only)            │
      │  LLM calls ──────────► MODEL ROUTER (only allowed host #1)    │
      │  tool calls ─────────► GUARDRAIL ENGINE (only allowed host #2)│
      │  retrieval ──────────► RETRIEVAL API (only allowed host #3)   │
      └───────────────────────────────────────────────────────────────┘
```

**HRM-03 enforcement:** container joins an internal Docker network with no default route; an egress proxy allow-lists exactly `model-router:8080`, `guardrail-engine:8081`, `retrieval-api:8082`. Verified by a CI test that curls an external host from inside a tenant container and asserts failure.

## 4. Provisioning & installation (HRM-01..02, 04)

### 4.1 Image

```dockerfile
# Dockerfile.hermes-runtime
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl git python3 python3-pip tini
# Pin: install then hard-checkout the tested tag (record in versions.lock)
RUN curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash \
 && cd $HERMES_HOME && git checkout ${HERMES_PINNED_TAG}
ENV HERMES_HOME=/opt/hermes
COPY base-skills/ /opt/hermes/skills-base/     # read-only Equator pack skills
ENTRYPOINT ["tini","--","hermes","gateway"]     # headless, driven via internal API
```

- **HRM-01 (P0):** `HERMES_PINNED_TAG` lives in `versions.lock`; upgrades only via: build candidate image → full eval harness on staging (PRD-07) → canary 1 tenant → fleet. Never track main.
- **HRM-02 (P0):** Provisioner API: `POST /v1/runtimes {tenant_id}` → creates container with CPU 0.5 / RAM 1G limits, named volume `tenant-{id}-data`, renders config from pack bundle + tenant profile; also `suspend`, `snapshot`, `destroy`, `restart`. Idempotent; state in Postgres `runtimes` table.
- **HRM-04 (P1):** Nightly volume snapshots (borgbackup or tar→S3, encrypted); monthly restore drill — agent memory **is customer value**.

### 4.2 Agent definition — the four-part object (Foundation §3.1)

| Part | Implementation | Source |
|---|---|---|
| Instructions | System prompt assembled at provision/update time: core Equator persona + industry-pack persona + tenant Business Profile (KNW-09) + autonomy level | `equator-packs` → pack compiler → rendered into `/data/config` |
| Model | Hermes pointed at Model Router as an OpenAI-compatible endpoint (`hermes model → http://model-router:8080/v1`) — never at Anthropic directly | Router config per task class |
| Integrations | Tool manifest per pack: typed HTTP tools + MCP servers exposed by Guardrail Engine facade (`whatsapp.send_template`, `catalog.lookup`, `crm.get_outstanding_balance`, `escalate.to_owner` …) | PRD-06 |
| Skills | (a) Equator base skills, read-only, from pack bundle; (b) tenant-learned skills Hermes writes to `/data/skills-learned/` — **quarantined to that tenant** (HRM-06) | packs repo + tenant volume |

- **HRM-05 (P0):** MVP ships ONE hero agent (Support). Config schema already supports `agents[]` with separate instructions + tool scopes sharing the tenant knowledge layer, so Content/Sales/Reviews add as config in Phase 2, not re-architecture.

## 5. Model Router (HRM-07..10) — the #1 margin lever

`apps/model-router` — Fastify, OpenAI-compatible (`/v1/chat/completions`), stateless. Every Hermes call carries headers `x-tenant-id`, `x-agent`, `x-task-class` (set via Hermes request templating; router infers class from a classifier prompt if absent).

### 5.1 Routing table (config, not code — HRM-10)

```yaml
# router.config.yaml (per-pack overrides allowed; changes require eval gate)
classes:
  classify_extract:   {model: claude-haiku,  max_context: 4k,  cache: semantic}
  draft_routine:      {model: claude-haiku,  max_context: 8k,  cache: semantic}
  reason_judge:       {model: claude-sonnet, max_context: 24k, cache: prompt}
  vernacular_stt:     {provider: stt-vendor, metered_as: stt_seconds}
fallbacks: {claude-haiku: claude-sonnet}     # on refusal/low-confidence
```

Targets: classify/extract < ₹0.10/interaction; Sonnet only where evals prove Haiku regresses (Opus-class only with explicit eval evidence).

### 5.2 Requirements

- **HRM-07 (P0):** every call logged: tenant_id, agent, task class, model, input/output tokens, latency, cost ₹ (pricing table in config) → `tokens.metered` event → `metering_daily` aggregate. This powers usage billing and the COGS dashboard.
- **HRM-08 (P0):** per-tenant budgets: **soft** daily limit → dashboard banner + ops alert; **hard** limit → runtime suspended, owner notified on WhatsApp ("Aaj ka usage limit ho gaya — kal subah resume hoga / upgrade karein"). **Loop detection:** > N identical tool-call signatures or > M router calls within one task → suspend task, flag ops.
- **HRM-09 (P0):** Anthropic **prompt caching** on the Business Profile block (repeats every call); per-class max context budgets enforced (router truncates retrieval context with a warning event rather than blowing the budget).
- **HRM-10 (P1):** routing-table changes deploy through the eval harness — a class down-route that drops golden-set pass rate below threshold is blocked.

## 6. Guardrail & Approval Engine (HRM-11..14)

Sits between the runtime and every connector. Hermes proposes; the engine decides.

```
Hermes tool call → Guardrail Engine
  1. schema-validate args against tool JSON Schema (PRD-06) — reject malformed regardless of model intent (SEC-08)
  2. look up policy: policy[tenant][tool] ∈ {AUTO, APPROVE, BLOCK}
  3. AUTO    → forward to connector, log action.executed
     APPROVE → create approvals row → action.proposed event → deliver draft card
               (WhatsApp via PRD-02 /v1/wa/send-approval + dashboard realtime)
               → on decision: approved/edited → execute; rejected → inform agent
               → decision recorded (action.decided) + edit captured (FBK-02)
     BLOCK   → structured refusal returned to agent ("policy: cannot spend money")
  4. append-only audit row for every proposal + decision + external result IDs
```

- **HRM-11 (P0):** launch defaults: all money/accounting/brand-facing actions = APPROVE; read-only = AUTO. Policy table editable per tenant per tool from Settings (PRD-05) and admin console.
- **HRM-12 (P0):** graduated autonomy: flip APPROVE→AUTO only when (a) ≥ 25 consecutive un-edited approvals for that task type AND (b) owner explicitly confirms (dashboard or WhatsApp prompt). Every flip audited, reversible in one tap; counter resets on any edit/reject.
- **HRM-13 (P0):** kill switch — per-tenant and global: stops runtimes accepting work (provisioner suspend), cancels scheduled jobs (PRD-06), leaves audit record. Reachable from dashboard Settings, ops CLI (`equatorctl kill --tenant X|--all`), and owner WhatsApp command "PAUSE". Monthly drill.
- **HRM-14 (P0):** full immutable audit: proposed action, decision, actor, timestamps, resulting external IDs (wa_message_id, invoice no, post id) → Postgres audit_log + event stream.

## 7. Conversation flow (hero agent, end-to-end)

1. `msg.received` (customer) → core-api `/v1/agent/inbound` → tenant runtime.
2. Hermes loop: plan → **retrieve** (`POST retrieval-api /v1/retrieve` with tenant_id, query, k) → reason (router: `classify_extract` for intent/language, then `draft_routine` or `reason_judge`) → tool call `whatsapp.send_session_message` → Guardrail (APPROVE at launch) → owner card → approve → send → observe delivery.
3. Low retrieval score / complaint sentiment / VIP → `escalate.to_owner` instead (WAP-08).
4. All hops traced (Otel) and evented.

Latency budget for <2 min target: webhook→enqueue <1s · classify 2s · retrieve 1s · draft 6s · owner approval is the human variable — so the **draft must reach the owner < 15s** after the customer message; measure this as an internal SLO.

## 8. Development plan

| Week | Deliverables |
|---|---|
| 9 | Hermes image built + pinned (versions.lock); headless boot in tenant network; egress-lock CI test; Provisioner create/destroy/suspend |
| 10 | Model Router v1: OpenAI-compat proxy → Anthropic SDK; task-class routing; per-call metering → events; prompt caching on profile block |
| 11 | Guardrail Engine: schema validation, policy table, APPROVE flow creating approvals + WhatsApp cards (with PRD-02); audit rows |
| 12 | Metering aggregation → `metering_daily`; retrieval wired (PRD-04 `/v1/retrieve`); hero agent answers seeded FAQ on staging tenant |
| 13 | Budgets soft/hard + runtime suspension + owner notification; loop detection; COGS numbers visible (PRD-07 dashboard) |
| 14 | Kill switch on all 3 surfaces + drill; snapshot/restore of a tenant volume |
| 15 | Graduated-autonomy counters + owner confirmation prompt; edited-approval capture verified as labeled examples |
| 16 | **MVP gate:** hero flow live on all partners; eval suite green on prod config; hard-budget + kill-switch drills passed; draft-to-owner p95 < 15s |

## 9. Acceptance criteria (P0)

- [ ] A tenant container cannot reach any host except router/guardrail/retrieval (CI-verified).
- [ ] No LLM call bypasses the router; router logs reconcile with Anthropic invoice ±5%.
- [ ] A money-class tool call can never execute without an approval row (attempt-to-bypass test).
- [ ] Hard budget suspends within 60s of breach; owner gets WhatsApp notice; resume works.
- [ ] "PAUSE" from owner WhatsApp stops new agent work < 10s; audit row present.
- [ ] Autonomy flip requires 25 clean approvals + explicit owner confirm; reset-on-edit tested.
- [ ] Hermes version bump with a deliberately-broken prompt fails the eval gate and does not deploy.
- [ ] Tenant volume restore drill: memory + learned skills intact.

## 10. Risks

| Risk | Mitigation |
|---|---|
| Hermes breaking changes / preview instability | Pin + eval-gated upgrades; wrapper owns all behavior; tool/knowledge/guardrail layers are runtime-agnostic → documented exit path to a replacement loop (e.g. bespoke orchestrator) with ≤2-week swap estimate |
| Runaway loops burning tokens | HRM-08 budgets + loop detection + weekly COGS review ritual |
| Prompt injection via customer messages / retrieved content | SEC-08: untrusted-data wrapping in context, tool allow-lists per agent, schema+policy validation on every call regardless of model output |
| Per-tenant container density limits on compose | 0.5 vCPU/1G quotas; ADR-002 k3s trigger at ~20 tenants |
