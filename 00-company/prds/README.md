# Equator AI — MVP PRD Set v1.1

Twelve interlocking PRDs that turn the Foundation Document v1.0 and Technical PRD v1.0 into an executable 16-week build plan for the MVP hero flow. v1.1 closes three gaps found in audit: the Core API hub (PRD-09), the agent's actual behavior + pack content (PRD-10), and the human operations program for Phase 0 (PRD-11).

**Read PRD-00 first** — it contains the program timeline, dependency graph, team split, and the master tool checklist.

| File | Covers | Read if you own |
|---|---|---|
| PRD-00-Master-Plan.md | Program overview, 16-week timeline, dependencies, tooling, exit criteria | Everyone |
| PRD-01-Foundation-Infra-Multitenancy.md | Cloud, CI/CD, databases, events, secrets, tenancy contract, isolation tests | Backend/infra |
| PRD-02-WhatsApp-Integration.md | Meta setup, Gateway Service, templates, sessions, voice notes, compliance | WhatsApp/integrations |
| PRD-03-Hermes-Agent-Runtime.md | Hermes containers, Model Router, guardrails, budgets, kill switch | Backend/agents |
| PRD-04-Knowledge-Layer-Obsidian.md | Obsidian vault + pack compiler, Qdrant, Neo4j, ingestion, Retrieval API | Knowledge/ML |
| PRD-05-Dashboard-UI-UX.md | Owner dashboard, onboarding wizard, approvals UX, admin console | Frontend |
| PRD-06-Connectors-Execution-Layer.md | Typed tools, Zoho, Tally bridge, scheduler, Razorpay | Integrations |
| PRD-07-Feedback-Evals-Learning.md | Event backbone, edit capture, golden sets, eval gate, COGS dashboard | ML/quality |
| PRD-08-Security-Privacy-Compliance.md | DPDP, prompt-injection defense, access control, incident response | Everyone (cross-cutting) |
| PRD-09-Core-API-Approvals.md | Auth, tenant registry, approvals state machine, agent routing, SSE | Backend |
| PRD-10-Agent-Behavior-Launch-Packs.md | System prompt, always/never rules, escalation tree, pack content (FAQs, templates, tone) | Founder / pack author |
| PRD-11-Operations-Concierge-Playbook.md | Partner recruitment, agreements, concierge SOP, capture ritual, human→agent transition | Founder / ops |

Conventions: requirement IDs (HRM/WAP/KNW/DSH/CON/FBK/SEC) are inherited from the Technical PRD v1.0. Priorities: P0 = MVP blocker, P1 = by Month 8, P2 = later. Store this set in the Obsidian vault under `00-company/prds/` and bump version headers on change.
