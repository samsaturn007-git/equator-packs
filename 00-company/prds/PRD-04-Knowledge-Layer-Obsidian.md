# PRD-04 — Knowledge Layer: Obsidian Vault (internal) + Production Org Brain (Qdrant + Neo4j)

| Field | Value |
|---|---|
| Document | PRD-04 v1.0 |
| Requirement IDs | KNW-01..10 |
| Priority | P0 |
| Depends on | PRD-01 (infra) |
| Blocks | PRD-03 (Retrieval API consumer), PRD-05 (coverage report), PRD-07 (pack golden sets) |

---

## 1. Purpose — two deliverables, never confused

Per Foundation §3.4: the "Obsidian-style second brain" is the **mental model**; production is a vector DB + knowledge graph. This PRD ships both, cleanly separated:

- **Deliverable A — internal Obsidian vault**: the team's authoring environment for industry packs, skills, prompts, connector notes and experiments, compiled into deployable pack bundles. *Never a production backend.*
- **Deliverable B — production knowledge layer**: multi-tenant Qdrant (semantic retrieval), Neo4j (entities & relationships), Postgres (records), Redis (live state), fed by an ingestion pipeline and served through one Retrieval API.

Hard rule inherited from the Foundation doc: **we do not ship a multi-tenant SaaS on top of a single-user note app.**

---

## 2. Deliverable A — Internal Obsidian setup (KNW-01..04)

### 2.1 Vault setup (Week 1)

1. Create repo `equator-packs` on GitHub. Clone locally; open the folder as an Obsidian vault.
2. Install Obsidian (desktop, free) for every team member. Community plugins: **obsidian-git** (auto pull/commit/push, 10-min interval, or plain git CLI for engineers), **Dataview** (queries over frontmatter), **Templater** (note templates). Nothing else — keep the vault boring and portable.
3. Commit `.obsidian/` config (shared settings, templates) but gitignore workspace/cache files.
4. Branch discipline: pack changes via PR; CI (pack compiler, §2.4) validates every PR.

### 2.2 Vault structure (KNW-01)

```
equator-vault/
  00-company/            # positioning, PRDs (this set), decisions (ADRs), runbooks
  10-packs/
    restaurant/
      pack.md            # pack manifest (frontmatter: pack, version, channels, kpis)
      agents/support.md  # persona, escalation rules, tone
      faqs/…             # canonical Q&A notes
      templates/…        # WhatsApp template starter texts
      kpis.md
    retail/ …            # same shape
    clinic/ …            # Phase 2
  20-skills/             # Equator-authored base skills (file-based, Hermes format)
  30-prompts/            # prompt fragments: core persona, guardrail phrasing, vernacular style guides
  40-connectors/         # integration notes: Zoho scopes, Tally XML quirks, Meta gotchas
  50-experiments/        # spike write-ups, STT benchmarks, ADR drafts
```

### 2.3 Note contract — frontmatter schema (KNW-02)

Every compilable note carries YAML frontmatter; **frontmatter is the API between humans and the compiler**:

```yaml
---
type: faq | persona | template | skill | kpi | prompt-fragment
pack: restaurant
agent: support
language: hinglish        # en | hi | mr | hinglish
channel: whatsapp
version: 1.2.0
status: draft | review | approved
---
```

Concierge phase feeds this: every manually-handled workflow in Weeks 1–8 gets written up as pack notes ("how we actually answered the catering enquiry") — this is how "fake the automation to learn the workflows" (Foundation §7.2) becomes product content.

### 2.4 Pack compiler (KNW-03) — Python CLI, runs in CI

```
packc build 10-packs/restaurant  →  dist/restaurant@1.2.0/
    instructions/support.md      (rendered persona: core + pack + placeholders for tenant profile)
    skills/…                     (validated Hermes skill files)
    templates/wa/*.json          (template defs ready for Meta submission)
    kpis.json                    tool-manifest.json
```

Compiler steps: parse vault → validate frontmatter against JSON Schema → lint (broken wikilinks, missing translations, banned phrases) → render Jinja templates → emit versioned artifact → publish to artifact store (GitHub Releases or S3). CI blocks merge on validation failure. Provisioner (PRD-03) consumes `pack@x.y.z` at tenant create/update. **This is how "new industry = days of configuration, not months of code" becomes real.**

### 2.5 Prototyping loop (KNW-04, P1)

A dev-only Hermes instance may point at the vault via local RAG to test pack content pre-compile. Guarded: this path exists only in `dev`, code-fenced by env check, and the isolation suite asserts no production service mounts the vault.

---

## 3. Deliverable B — Production knowledge layer

### 3.1 Stores (recap of contract)

| Store | Tech | Holds | Isolation |
|---|---|---|---|
| Vector | Qdrant (self-hosted docker, v1.x) | chunked embeddings: business profile, catalogue/menu, FAQs, policies, curated past conversations, reviews, post history | collection per tenant `t_{id}`; middleware injects filter regardless |
| Graph | Neo4j Community 5.x | Business, Product, Customer, Campaign, Channel, Order, Review, Outcome + relationships | `tenant_id` on every node/edge; query wrapper injects predicate; separate DB per Scale tenant later |
| Records | PostgreSQL 16 | canonical rows (PRD-01 §5.2) | RLS |
| Live | Redis 7 | conversation context, session windows, locks, semantic answer cache | key prefix `tenant:{id}:` + ACL users |

**Open decision (Week 5 spike, ADR-004):** Qdrant vs pgvector. Default Qdrant (payload filtering, snapshot ops); pgvector acceptable if the team strongly prefers one database — the Retrieval API hides the choice either way.

### 3.2 Embeddings (KNW-07)

Multilingual is mandatory — Hindi/Marathi/Hinglish/English must share one vector space. Benchmark **bge-m3 (self-hosted, 1024-dim)** vs a managed multilingual endpoint on a retrieval eval built from 100 real vernacular queries collected during concierge (Week 5–6). Decide by Recall@5 + latency + cost; record ADR-005. Chunking: 300–500 token chunks, 15% overlap; menu/catalogue items chunk per-item with structured payload (`{name, price, tags}`).

### 3.3 Ingestion pipeline (KNW-05..06)

Python 3.12 workers, **Celery + Redis broker** for MVP (Temporal spike in Phase 0 → ADR-006; switch in Phase 2 if durable workflows earn it). One connector-agnostic contract:

```
fetch → normalize (canonical schema) → chunk → embed → upsert vectors
     → upsert graph nodes/edges → record sync watermark (source, source_id, synced_at)
```

MVP sources (KNW-05): website scrape (httpx + trafilatura, robots-respecting, same-domain, depth 2), product/menu upload (CSV template + photo-of-menu extraction via vision model in admin console), Google Business Profile (API), Instagram posts (Graph API, once tokened), WhatsApp catalogue (Cloud API), reviews per pack (Google; Zomato/Swiggy scrape/exports where APIs are absent — mark provenance), CRM records via Tier-A connector (Zoho, PRD-06).

Continuous sync (KNW-06): webhook-driven where available; else incremental polls (15 min–24 h per source); every object stamped for traceability; failures → `sync.completed{status:failed}` events + admin console visibility.

### 3.4 Graph schema v1 (Cypher)

```cypher
(:Business {tenant_id, name, industry_pack, tone, locale})
(:Product  {tenant_id, name, price, tags})
(:Customer {tenant_id, phone_hash, name?, segment})   // phone hashed per SEC-07
(:Campaign {tenant_id, channel, started_at})
(:Review   {tenant_id, source, rating, text_ref})
(:Outcome  {tenant_id, kind, value, at})
(:Message  {tenant_id, channel, direction, at, ref})

(Business)-[:SELLS]->(Product)
(Customer)-[:ORDERED {at, value}]->(Product)
(Campaign)-[:PROMOTED]->(Product)   (Campaign)-[:DROVE]->(Outcome)
(Customer)-[:SENT]->(Message)       (Customer)-[:WROTE]->(Review)
```

Why the graph earns its keep in MVP even with one agent: "regulars who haven't visited in 3 weeks" and "top products this customer ordered" are single Cypher queries that make the hero agent's answers feel like it *knows the business* — RAG alone can't do relational questions.

### 3.5 Retrieval API (KNW-08) — the only door

`services/retrieval-api` — FastAPI:

```
POST /v1/retrieve
{ tenant_id, agent, query, k: 8, filters?: {type, language}, graph_expand?: true }
→ { chunks: [{text, score, source, source_id}], entities?: [...], confidence: 0.0–1.0 }
```

Hybrid search: vector (Qdrant) + keyword (Postgres FTS or Qdrant sparse) fused via RRF; optional graph expansion pulls the entities the top chunks mention (1-hop). `confidence` (top-score calibrated) feeds the escalation rule (WAP-08). Hermes consumes retrieval **only** through this API — never raw DB access (network-enforced, PRD-03 §3).

### 3.6 Business Profile object (KNW-09, P1 — build v1 in Week 9)

Compiled, cached summary per tenant: identity, tone of voice, top products w/ prices, hours, price band, delivery zones, no-go topics. Regenerated nightly + on significant sync change; injected into every agent prompt and **prompt-cached** (HRM-09). Stored in Postgres + rendered markdown block.

### 3.7 Cold-start & data-quality tooling (KNW-10, P1)

Onboarding coverage report after first ingestion: "no prices found for 12 menu items", "hours missing", "0 FAQs — answer these 10 common questions". Rendered in the dashboard wizard (PRD-05) and as agent-assisted cleanup tasks queued to the owner over WhatsApp.

## 4. Development plan

| Week | Deliverables |
|---|---|
| 1 | Vault repo + structure + Obsidian setup for team; note templates (Templater) |
| 2 | Frontmatter JSON Schema; first restaurant pack skeleton |
| 3–4 | Concierge learnings → pack notes weekly ritual; compiler v0 (parse+validate) in CI |
| 5 | Qdrant up; embedding benchmark harness; vernacular query set collection begins |
| 6 | Ingestion worker v0: website scrape + menu CSV → chunks → vectors; sync watermarks |
| 7 | Retrieval API v0 (vector-only) answering real partner FAQs; confidence score v0 |
| 8 | **Phase-0 gate:** retrieval quality spot-checked on 50 real queries ≥ 80% "useful" (human judgment) |
| 9 | Business Profile v1 + nightly regen; hybrid (add keyword + RRF) |
| 10–11 | Neo4j up; graph schema v1; ingestion writes Product/Customer/Message nodes; query wrapper w/ tenant predicate; isolation tests extended |
| 11 | Compiler v1: full bundle emit (instructions/skills/templates/kpis/tool-manifest), versioned artifacts; Provisioner consumes |
| 12 | Graph expansion in Retrieval API; reviews + Google Business sources |
| 13 | Coverage report v0 in wizard; embedding ADR finalized |
| 14–16 | Retrieval evals in harness (PRD-07); prompt-cache integration verified; polish + Recall@5 ≥ 0.85 on golden retrieval set |

## 5. Acceptance criteria (P0)

- [ ] `packc build` produces a versioned bundle from the restaurant pack; provisioning a staging tenant from it yields a working agent persona + templates.
- [ ] CI fails on invalid frontmatter / broken wikilinks in the vault.
- [ ] Retrieval: tenant-A canary chunk never returned for tenant-B (isolation suite); Recall@5 ≥ 0.85 on the vernacular golden retrieval set.
- [ ] Hinglish query "veg options hai kya?" retrieves menu items with prices for a seeded café.
- [ ] "Customers who haven't ordered in 21 days" Cypher returns correct set on seeded data.
- [ ] Every ingested object carries source/source_id/synced_at; re-runs are idempotent.
- [ ] No production service reads the Obsidian vault (CI assertion).

## 6. Risks

| Risk | Mitigation |
|---|---|
| Vault sprawl / stale notes | Frontmatter `status` + compiler ignores non-approved; weekly gardening in concierge ritual |
| Vernacular retrieval quality | Multilingual embedding benchmark on real queries; hybrid search; golden retrieval set from day 1 |
| Scrape brittleness (Zomato/Swiggy) | Mark provenance, prefer exports/APIs, degrade gracefully — reviews are P1 enrichment not hero-flow blocking |
| Graph write complexity slowing ingestion | Graph writes async after vector upsert; vector path is the hero-flow critical path |
