# PRD-01 — Foundation: Infrastructure, DevOps & Multi-Tenancy

| Field | Value |
|---|---|
| Document | PRD-01 v1.0 |
| Requirement IDs | SEC-01..05, INF-* |
| Priority | P0 — everything else builds on this |
| Depends on | Nothing (Day-1 workstream) |
| Blocks | PRD-02..08 |

---

## 1. Purpose

Stand up the shared substrate every component runs on: repos, environments, databases, event stream, secrets, CI/CD, observability, backups — and above all the **tenancy contract** that guarantees one business's data can never leak into another's context.

## 2. Scope

**In (MVP):** monorepo + CI, dev/staging/prod environments on Docker Compose across 2–3 VMs in an India region, PostgreSQL 16 with row-level security, Redis 7, Redpanda, Infisical secrets, isolation test suite in CI, nightly backups + monthly restore drill, OpenTelemetry + Grafana/Prometheus/Loki + Sentry.

**Out (Phase 2+):** Kubernetes/k3s migration (design decision only in MVP), mTLS between all services (Month 4), single-tenant export tooling (SEC-05 design hooks only), multi-region.

## 3. Environments

| Env | Where | Data | Purpose |
|---|---|---|---|
| dev | Each engineer's machine, `docker compose up` | Seeded fake tenants (`seed.ts` creates "Cafe Aroma" + "Style Studio") | Daily development |
| staging | 1 VM, prod-shaped compose | Anonymized copies + fake tenants | Eval gate runs here; Meta test numbers |
| prod | 2 VMs (app + data) to start | Real tenants | Design partners |

Hard rule: **no shared databases across environments.** Separate VMs or at minimum separate compose projects + volumes + credentials.

### 3.1 VM sizing (start)

- `app-1`: 8 vCPU / 16 GB — gateway, core API, dashboard, router, connectors, per-tenant Hermes containers (≈0.5 vCPU/1 GB each, 10 tenants fits).
- `data-1`: 4 vCPU / 16 GB / 200 GB SSD — Postgres, Redis, Qdrant, Neo4j, Redpanda.
- AWS ap-south-1 (Mumbai) preferred for data-locality; Hetzner acceptable for cost if founders accept EU hosting for infra-only period — **decide Week 1, record as ADR-001**. All customer data stays in-region once real tenants onboard (Technical PRD §11).

## 4. Repository layout

```
equator-platform/            # monorepo (Turborepo or Nx)
  apps/
    core-api/                # NestJS — auth, tenants, approvals, conversations (full spec: PRD-09)
    wa-gateway/              # NestJS/Fastify — all Meta I/O (PRD-02)
    model-router/            # Fastify — OpenAI-compatible proxy (PRD-03)
    guardrail-engine/        # can live inside core-api initially
    dashboard/               # React 18 + Vite (PRD-05)
    admin-console/           # React — internal only (PRD-05)
  services/
    ingestion/               # Python 3.12 + Celery workers (PRD-04)
    retrieval-api/           # Python FastAPI (PRD-04)
    eval-harness/            # Python (PRD-07)
  packages/
    shared-types/            # zod schemas + generated TS types, event schemas
    tool-contracts/          # JSON Schemas for typed tools (PRD-06)
  infra/
    compose/                 # docker-compose.{dev,staging,prod}.yml
    migrations/              # SQL migrations (dbmate or Prisma Migrate)
    scripts/                 # backup.sh, restore.sh, provision-tenant.ts
equator-packs/               # separate repo = the Obsidian vault (PRD-04)
```

## 5. The tenancy contract (SEC-01..05)

A tenant = one business. Every engineer memorizes these five rules:

- **SEC-01 (P0):** Every row, vector, graph node, file, queue message and log line carries `tenant_id` (UUID v7). No API path returns data without a tenant scope resolved from auth (JWT claim `tid`). Middleware in core-api rejects any handler not declaring tenant scoping.
- **SEC-02 (P0):** One Hermes container per tenant, own volume/memory/skills (enforced in PRD-03).
- **SEC-03 (P0):** Qdrant: one collection per tenant (`t_{tenant_id}`); Neo4j: `tenant_id` on every node/edge, queries via a wrapper that injects `WHERE n.tenant_id = $tid`; Postgres: RLS on every tenant table.
- **SEC-04 (P0):** All per-tenant secrets (WABA tokens, OAuth, bridge keys) live in Infisical under path `/tenants/{tenant_id}/…`, injected at runtime, never in images/env-files/git. Pre-commit hook (gitleaks) blocks secret commits.
- **SEC-05 (P1, design now):** every store's provisioning script accepts `--dedicated` so a tenant can later be exported to its own stack; document the export runbook stub.

### 5.1 Postgres RLS pattern (copy-paste standard)

```sql
CREATE TABLE messages (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id uuid NOT NULL REFERENCES tenants(id),
  -- ...
);
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON messages
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

The API sets `SET LOCAL app.tenant_id = $1` per request inside a transaction. A `service_role` bypass exists only for the admin console and ingestion workers, and every bypass query is logged.

### 5.2 Core schema v1 (Postgres)

Tables (all with `tenant_id`, `created_at`, `updated_at` unless noted):

- `tenants` (no tenant_id): id, name, industry_pack, plan, status(active|suspended|killed), locale, timezone, wa_business_number, owner_phone
- `users`: phone, role(owner|staff|admin), otp state
- `conversations`: channel(owner|customer), wa_thread_key, customer_phone_hash, status, session_expires_at
- `messages`: conversation_id, direction, type(text|voice|template|interactive), body_ref, wa_message_id, status(sent|delivered|read|failed)
- `approvals`: action_id, tool_name, payload_json, draft_text, status(pending|approved|edited|rejected|expired), decided_by, decided_via(whatsapp|dashboard), decided_at, edit_final_text
- `scheduled_jobs`: kind, run_at, payload, status, idempotency_key
- `metering_daily`: date, model, task_class, input_tokens, output_tokens, cost_inr, wa_conversations, stt_seconds
- `audit_log` (append-only, no UPDATE/DELETE grants): actor, action, entity, before/after refs, at

## 6. Event backbone (Redpanda)

Single-node Redpanda in dev/staging; 3-node in prod later. Topics per FBK-01 (`msg.received`, `msg.sent`, `action.proposed`, `action.decided`, `action.executed`, `action.failed`, `outcome.recorded`, `tokens.metered`, `sync.completed`). All payloads validated against JSON Schemas in `packages/shared-types/events/`; `tenant_id` mandatory; producers use keyed partitions by tenant for ordering.

## 7. CI/CD (GitHub Actions)

Pipeline on every PR / merge to main:

```
lint + typecheck + unit tests
  → build docker images (tagged git-sha)
  → ISOLATION TESTS (SEC gate — see §8)
  → EVAL HARNESS (FBK-05 gate, from Week 11)
  → deploy staging (auto on main)
  → manual approval gate
  → deploy prod (compose pull + up, per-service)
```

Pack bundles (`equator-packs`) version and deploy **independently** of platform code.

## 8. Isolation test suite (CI-enforced, Week 4)

Automated suite that, against a fresh stack:

1. Creates tenants A ("Cafe Aroma") and B ("Style Studio") with distinctive canary strings (e.g. product "AROMA-SECRET-BLEND-9931").
2. Seeds Postgres rows, Qdrant vectors, Neo4j nodes, Redis keys, agent memory files for both.
3. Asserts every retrieval path — `/v1/retrieve`, graph query wrapper, any core-api list endpoint, Hermes memory recall (PRD-03), dashboard APIs — never returns A's canary under B's auth. Includes negative tests: forged JWT tid, missing filter, direct-DB service-role misuse simulation.
4. Fails the build on any leak. Runs on every merge to main.

## 9. Observability

- **OpenTelemetry** SDK in every service; trace continues gateway → core-api → router → runtime → connector. Export to Grafana Tempo (or Jaeger) on data-1.
- **Prometheus + Grafana** dashboards: request latency p50/p95, queue depth, per-tenant token spend (from metering), WABA quality rating, Hermes container CPU/RAM.
- **Loki** for logs (structured JSON, `tenant_id` label — but scrub message bodies).
- **Sentry** for exceptions (dashboard + backend).
- **Alerting**: Grafana → ops WhatsApp group + Slack. P0 alerts: webhook 5xx rate, queue lag > 60s, tenant hard-budget hit, WABA quality drop, disk > 80%.

## 10. Backups & DR

- Nightly: `pg_dump`, Neo4j dump, Qdrant snapshot, tenant Hermes volumes (tar to object storage, encrypted, 30-day retention).
- Monthly restore drill on staging with checklist; record duration. Targets: **RPO 24h, RTO 4h**.

## 11. Development plan (weeks — matches PRD-00 timeline)

| Week | Deliverables |
|---|---|
| 1 | GitHub org + monorepo scaffold (Turborepo, NestJS, Vite apps compile); `docker-compose.dev.yml` with Postgres/Redis; ADR-001 cloud choice; provision VMs; Infisical org |
| 2 | Migrations tooling + core schema v1; RLS pattern + middleware; JWT auth skeleton with `tid` claim; gitleaks pre-commit |
| 3 | Redpanda in compose + event schema package + first producer/consumer smoke test; staging VM live with deploy workflow |
| 4 | Isolation test suite v0 wired into CI (Postgres + Redis paths); audit_log append-only enforcement |
| 5–6 | Backup/restore scripts + first drill; Otel + Grafana/Prometheus/Loki stack on data-1; Sentry wired |
| 7 | k3s spike → ADR-002 (adopt in Month 4+, or stay compose); isolation suite extended to Qdrant/Neo4j as PRD-04 lands |
| 8 | **Gate:** 2-tenant isolation fully green in CI; staging deploys automatic; alerts firing to ops WhatsApp |

## 12. Acceptance criteria (P0)

- [ ] `docker compose up` gives a new engineer a working full stack + seeded tenants in < 15 min.
- [ ] Isolation suite green in CI on every merge; a deliberately-broken RLS policy fails the build (tested once).
- [ ] All secrets resolvable only via Infisical; repo scan shows zero committed secrets.
- [ ] Restore drill completed within RTO on staging.
- [ ] Every service exports traces and structured logs with `tenant_id`.
- [ ] Prod deploy is one manual approval away from any green main commit.

## 13. Risks

| Risk | Mitigation |
|---|---|
| RLS bypass via service_role misuse | Bypass queries logged + reviewed weekly; isolation suite includes misuse simulation |
| Compose fragility as tenants grow | Tenant Provisioner (PRD-03) abstracts runtime placement so k3s swap is contained |
| Single-VM data blast radius | Nightly encrypted offsite snapshots; restore drill cadence |
