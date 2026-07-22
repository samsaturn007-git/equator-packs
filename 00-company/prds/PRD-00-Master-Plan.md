# PRD-00 — Equator AI MVP Master Plan & Program Overview

| Field | Value |
|---|---|
| Document | PRD-00 · Master Plan v1.1 |
| Derived from | Foundation Document v1.0 · Technical PRD v1.0 (July 2026) |
| Owner | Founder / Engineering Lead |
| Status | Ready for build |
| Audience | Everyone — read this first |
| v1.1 change | Gap audit added PRD-09 (Core API & Approvals — the hub every service calls), PRD-10 (Agent behavior + launch pack content — what the product actually says), PRD-11 (Concierge SOP & design-partner playbook — the human program Phase 0 runs on) |

---

## 1. What we are building (one paragraph)

The Equator MVP is the **hero flow**: a non-technical Indian business owner connects their WhatsApp Business number and 2–3 channels, and within 48 hours an AI Support/Conversation agent answers their customers 24/7 in Hinglish/Hindi/Marathi/English — with every reply drafted by AI and approved by the owner from WhatsApp with one tap. Behind it sits one horizontal core: a per-tenant Hermes Agent runtime, a Claude-powered Model Router, a knowledge layer (Qdrant + Neo4j + Postgres + Redis), a WhatsApp Gateway we own, an approvals engine, and a React dashboard.

## 2. MVP exit criteria (from Technical PRD §1.3 — non-negotiable)

| # | Metric | Target |
|---|---|---|
| 1 | Design partners live | 5–10 businesses across Retail + Restaurant packs |
| 2 | Support-agent first response | < 2 minutes, 24/7 |
| 3 | Draft acceptance rate | ≥ 70% approved with ≤ 1 edit |
| 4 | Cost to serve (Growth tier) | ₹3,000–₹5,000 / customer / month |
| 5 | Task reliability | ≥ 95% tool calls succeed or fail safely |
| 6 | Cross-tenant leakage | 0 incidents (CI-enforced isolation tests) |

## 3. The PRD map

Each PRD is independently executable but has explicit dependencies. Build order follows the numbering with deliberate overlaps.

| PRD | Title | Owns | Depends on |
|---|---|---|---|
| PRD-01 | Foundation: Infrastructure, DevOps & Multi-Tenancy | Cloud, environments, CI/CD, Postgres/Redis/Redpanda, tenancy contract, secrets | — (start day 1) |
| PRD-02 | WhatsApp Integration | Meta/WABA setup, Gateway Service, templates, session logic, compliance, voice notes | PRD-01 |
| PRD-03 | Hermes Agent Runtime | Hermes containerization, Model Router, Guardrail/Approval Engine, kill switch, metering | PRD-01, PRD-02 (approval delivery) |
| PRD-04 | Knowledge Layer (Obsidian + Production Org Brain) | Internal Obsidian vault, pack compiler, Qdrant, Neo4j, ingestion, Retrieval API | PRD-01 |
| PRD-05 | Owner Dashboard UI/UX | React app, onboarding wizard, approvals queue, activity feed, settings, admin console | PRD-01, PRD-02, PRD-03 (APIs) |
| PRD-06 | Connectors & Execution Layer | Typed tool contract, Zoho, Tally bridge design, scheduler, Razorpay | PRD-01, PRD-03 (guardrails) |
| PRD-07 | Feedback, Evals & Learning Loop | Event schemas, golden sets, eval harness, edit capture, COGS dashboard | PRD-01 |
| PRD-08 | Security, Privacy & Compliance | Encryption, DPDP, prompt-injection defense, audit, access control | All (cross-cutting) |
| PRD-09 | Core API & Approvals Service | Auth, tenant registry, approvals state machine, agent routing, settings, SSE | PRD-01 |
| PRD-10 | Hero Agent Behavior & Launch Packs | System-prompt assembly, always/never rules, escalation tree, Restaurant + Retail content | PRD-04, PRD-07 |
| PRD-11 | Operations: Concierge SOP & Partner Playbook | Partner recruitment, agreements, concierge SLAs, capture ritual, human→agent transition | PRD-05 (admin console), PRD-09 |

Dependency graph:

```
PRD-01 Foundation ──┬──> PRD-09 Core API ──┬──> PRD-02 WhatsApp ──┐
                    ├──> PRD-04 Knowledge ─┼──────────────────────┼──> PRD-03 Hermes ──> PRD-05 Dashboard
                    ├──> PRD-07 Evals ─────┘                      │        │
                    └──> PRD-08 Security (wraps everything)       │        └──> PRD-06 Connectors
PRD-10 Packs/Behavior (content) ──> compiled via PRD-04 ──> loaded by PRD-03, tested by PRD-07
PRD-11 Operations (human program) ──> runs on PRD-05 admin console + PRD-09 data shapes, Weeks 1–8
```

## 4. Timeline — 16 weeks to MVP (Months 0–4)

### Phase 0 — Concierge Scaffolding (Weeks 1–8)

Goal: serve 5 design partners **manually through our pipes** while the automation is built underneath.

| Week | PRD-01 Infra | PRD-02 WhatsApp | PRD-04 Knowledge | PRD-05 Dashboard | PRD-07 Evals |
|---|---|---|---|---|---|
| 1 | Repos, CI, dev docker-compose, Postgres/Redis up | **Start Meta Business verification + Tech Provider application (longest lead time — day 1)** | Obsidian vault created, structure agreed | — | — |
| 2 | Secrets manager (Infisical), tenancy schema, RLS | Webhook endpoint live (verify handshake), test number | Pack note templates + frontmatter schema | Wireframes (Figma) for all MVP screens | Event topic schemas drafted |
| 3 | Redpanda up, staging env | Owner-channel number live, send/receive text | First Restaurant pack notes from concierge learnings | Design system tokens, shadcn setup | Redpanda producing from Gateway |
| 4 | Isolation test suite v0 in CI | Interactive buttons + templates CRUD v0 | Vault → concierge runbooks | Internal Admin Console v0 (tenant list, manual send) | Golden-set format defined |
| 5 | — | Voice-note download + STT spike (2 vendors) | Qdrant up, embedding spike (bge-m3 vs managed) | Admin console: conversation view + manual reply | First 20 golden scenarios written from real chats |
| 6 | Backup/restore scripts | Session-window enforcement | Ingestion worker v0: website scrape + menu CSV | Admin console: approvals log | Eval runner v0 (deterministic checks) |
| 7 | k3s spike (decision only) | Rate limiter + opt-out registry | Retrieval API v0 (`/v1/retrieve`) | OTP auth flow | LLM-judge rubric v0 |
| 8 | **Gate: 2-tenant isolation green in CI** | **Gate: 5 partners messaged manually via our Gateway** | **Gate: retrieval answers real FAQ queries** | **Gate: concierge fully run from admin console** | **Gate: eval runner scores golden set** |

### Phase 1 — Core + Hero Agent (Weeks 9–16)

Goal: the Support agent runs live on all design partners, human-approved, <2 min response.

| Week | PRD-03 Hermes | PRD-02 WhatsApp | PRD-04 Knowledge | PRD-05 Dashboard | PRD-06 Connectors | PRD-07 Evals |
|---|---|---|---|---|---|---|
| 9 | Hermes containerized, pinned, headless | Customer-channel onboarding for partner #1 (embedded signup or BSP fallback) | Business Profile object v1 | Approvals queue UI | Tool manifest v1 defined (JSON Schema) | — |
| 10 | Model Router v1 (OpenAI-compatible proxy, Claude + Haiku) | Command grammar: APPROVE/EDIT/REJECT buttons | Continuous sync watermarks | Activity feed | `whatsapp.send_*`, `catalog.lookup`, `escalate.to_owner` tools | Router change → eval gate wired |
| 11 | Guardrail Engine intercepting tool calls | Escalation/human-handoff flow | Graph schema v1 in Neo4j, ingestion writes nodes | Conversations read-only view | `scheduler.schedule` (Postgres-backed) | Golden set → 60 scenarios, vernacular heavy |
| 12 | Token metering → metering table | Template starter sets per pack submitted to Meta | Hybrid search (vector+keyword) + graph expansion | Settings & autonomy sliders | `crm.get_customer` stub against Postgres | Nightly eval vs prod config |
| 13 | Per-tenant budgets (soft/hard), loop detection | Quality-rating monitor + auto-throttle | Coverage report (cold-start tooling v0) | Usage view (₹, not tokens) | Zoho OAuth spike | Production sampling design |
| 14 | Kill switch (dashboard, CLI, WhatsApp "PAUSE") | Partner rollout: agent live on 3 tenants | Prompt-cached profile block | Onboarding wizard v1 | Razorpay subscription skeleton | Draft-acceptance metric live |
| 15 | Graduated-autonomy counter (25-approval rule) | Partner rollout: all tenants live | — | WhatsApp/dashboard approval race-safety | — | COGS dashboard v1 |
| 16 | **Gate: hero flow end-to-end, all partners, evals green, budget alarms tested, kill switch drill passed** | | | | | |

Phase 2 (Months 4–8: full agent menu, Zoho/Tally production, self-serve, k8s, analytics, billing) is specified inside each PRD as P1 sections — not required for MVP exit.

## 5. Team & tooling assumptions

- **Team**: 2–4 engineers + founder + 1–2 ops staff. Suggested split: (E1) Backend/infra — PRD-01, 03, 09; (E2) WhatsApp + integrations — PRD-02, 06; (E3) Frontend — PRD-05; (E4 or founder) Knowledge + evals + pack content — PRD-04, 07, 10; (Founder + ops) design partners + concierge — PRD-11. With 2 engineers, stretch timeline ~1.4×. PRD-09 (Core API) is on the critical path from Week 2 — it cannot wait for Phase 1.
- **Languages**: TypeScript (NestJS/Fastify) for API/gateway services; Python 3.12 for ingestion/ML/eval jobs.
- **Golden rules**: every PRD requirement keeps its ID (WAP-04, HRM-11 …) from the Technical PRD; every service emits tenant-scoped events; nothing customer-facing ships without the eval gate.

## 6. Master tool & account checklist (set up in Week 1)

| Category | Tool | Plan/Cost note |
|---|---|---|
| Code | GitHub org, monorepo (`equator-platform`) + `equator-packs` repo | Free/Team |
| CI/CD | GitHub Actions | Included |
| Cloud | AWS ap-south-1 (Mumbai) or Hetzner + CF; 2–3 VMs to start | ~₹15–30k/mo |
| Secrets | Infisical (cloud) or Doppler | Free tier OK for MVP |
| LLM | Anthropic API (Claude Sonnet + Haiku), OpenAI-compatible router in front | Usage |
| STT | Sarvam AI + Whisper-large-v3 benchmark | Usage |
| Vector DB | Qdrant (self-hosted docker) | Infra only |
| Graph | Neo4j Community 5.x | Infra only |
| DB/cache | PostgreSQL 16, Redis 7 | Infra only |
| Events | Redpanda (single node dev, 3-node prod later) | Infra only |
| Meta | Meta Business Portfolio (verified), Dev App, WhatsApp Cloud API, Tech Provider application; Gupshup/Interakt evaluated as BSP fallback | WABA conversation fees |
| Payments | Razorpay account (KYC early — takes days) | 2% txn |
| Observability | Grafana + Prometheus + Loki, Sentry (free tier), OpenTelemetry | Free/low |
| Design | Figma | Free tier |
| Knowledge authoring | Obsidian + obsidian-git | Free |
| Project tracking | Linear or GitHub Projects | Free tier |

## 7. Program-level risks (top 5)

| Risk | Mitigation | Owner |
|---|---|---|
| Meta Tech Provider approval delays | Apply Week 1; BSP fallback (Gupshup) behind same Gateway interface (WAP-01) | E2 |
| Hermes preview instability | Pin version; eval-gated upgrades; runtime-agnostic tool/guardrail layers (HRM-01) | E1 |
| Vernacular quality misses | Golden sets vernacular-first from Week 5; 2-vendor STT benchmark on partner audio | E4 |
| Token burn / margin destruction | Router + budgets + COGS dashboard live before any tenant goes AUTO | E1 |
| Scope creep past hero flow | This master plan is the scope contract; anything not in Phase 0/1 tables is Phase 2 | Founder |

## 8. How to use this PRD set

1. Read PRD-00 (this file) → assign owners per §5.
2. Week 1: execute PRD-01 §Development Plan Week 1 + PRD-02 §Meta setup in parallel.
3. Every PRD ends with **Acceptance Criteria** — a component is "done" only when all P0 criteria pass and its eval/isolation gates are green in CI.
4. Keep these PRDs in the Obsidian vault under `00-company/prds/` and update version headers on every change.
