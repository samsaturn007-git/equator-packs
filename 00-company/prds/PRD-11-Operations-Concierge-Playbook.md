# PRD-11 — Operations: Concierge SOP & Design-Partner Playbook

| Field | Value |
|---|---|
| Document | PRD-11 v1.0 |
| Requirement IDs | OPS-01..10 (new series) |
| Priority | P0 — Weeks 1–8 of the MVP *are* this document; engineering builds under it |
| Depends on | PRD-05 (admin console is the concierge tool), PRD-02 (pipes), PRD-09 (same data shapes) |
| Owner | Founder |

---

## 1. Purpose

The build plan's Phase 0 rule (Foundation §7.2): *run the agents manually behind the scenes; fake the automation to learn the real workflows.* That is an operations program, not a codebase. This PRD specifies: how to recruit 5–10 design partners, the partner agreement, the human concierge SOP with SLAs, the capture ritual that turns manual work into pack content, and the per-tenant transition from human → agent.

## 2. Design-partner recruitment (OPS-01..03)

- **OPS-01 ICP:** owner-operated Restaurant or Retail business; ₹3–15 lakh/month revenue; already active on WhatsApp + Instagram; ≥ 20 customer WhatsApp messages/day (enough signal); owner reachable and opinionated; within founder's city for in-person onboarding. Anti-ICP: franchises with HQ approval chains; businesses wanting "full auto from day 1"; < 10 messages/day.
- **OPS-02 Funnel:** founder-led — 30 warm outreaches → 15 demos → 8 signed → 5–10 live. Demo script: 10-min live roleplay on the founder's phone (fake café tenant on staging): customer asks in Hinglish, draft appears, one-tap approve. The demo *is* the pitch.
- **OPS-03 Partner terms (1-page agreement + DPA-lite):** Growth-tier features at Starter price (₹3,000/mo, usage waived during Phase 0) for 6 months; in exchange: weekly 30-min feedback call, permission to observe/handle their customer WhatsApp per consent language (PRD-08), anonymized-content usage for pack/golden material, logo/testimonial rights on results. Either side may exit with 2 weeks' notice; their data exported+deleted on exit (SEC-07 script).

## 3. Onboarding a partner (OPS-04) — human checklist, complements the wizard

Day 0 (in person, ~2h): agreement + consent signed → wizard steps 1–6 together → menu/catalogue digitized (photo→extraction, prices verified line-by-line with the owner — **this is where data quality is won**) → WhatsApp number plan (migrate to Cloud API when Tech Provider ready; interim: concierge answers from the owner's forwarded flow or a parallel Equator number per partner comfort, honestly labeled) → tone preset chosen with owner reading samples aloud → escalation contacts + quiet hours captured → owner taught the approval card (roleplay 3 approvals). Day 1–2: coverage report reviewed, gaps fixed; go-live checklist signed.

## 4. Concierge SOP (OPS-05..07) — humans behaving like the future agent

- **OPS-05 Staffing & hours:** Phase 0 coverage 9:00–21:00 IST, 7 days (24/7 arrives with the agent); rota of founder + 1–2 ops staff; ≤ 3 partners per person per shift.
- **OPS-06 The prime directive:** answer **only** from the tenant's profile, menu, and FAQ notes — *behave exactly like the agent will*. Unknown answer → do what the tree says (AGT-06): escalate to owner, don't improvise. Every improvisation poisons the golden data.
- **OPS-07 SLAs & mechanics:** first response < 2 min during coverage hours (measured — same events as the agent, PRD-09 shapes); off-hours auto-holding line + morning catch-up; all replies typed in the **admin console cockpit** (never from personal phones — pipes must carry everything); complaints: holding line + owner call within 15 min; every reply tagged with the FAQ note used or `NEW-QUESTION` flag.

## 5. The capture ritual (OPS-08) — how manual work becomes the product

Weekly, 90 min, founder + ops + pack author (E4):

1. `NEW-QUESTION` queue triaged → new FAQ notes drafted live into the vault (PRD-10 §10).
2. Escalations reviewed → tree thresholds tuned; template needs spotted.
3. 10 best real exchanges → anonymized → golden cases (PRD-07).
4. Owner feedback (from weekly calls) → wizard/copy/priority changes filed.
5. Counts checked against PRD-10 targets (15/30/45 FAQs by Wk 5/7/11).

Output artifact each week: one vault note `50-experiments/concierge-week-N.md` — this trail is the evidence for the Phase-0 gate.

## 6. Weekly partner call (OPS-09)

Fixed 30-min agenda: numbers (messages handled, response time, leads captured — from the same dashboards the product will show) → 3 best/3 worst replies reviewed → owner edits harvested → next week's one improvement promised → NPS-style pulse (1 question). Log in vault per partner.

## 7. Transition: human → agent per tenant (OPS-10)

Per-tenant ladder, entered only when pack-ready gate (PRD-10 §10.3) is green:

```
Stage 0  CONCIERGE   humans answer in cockpit                          (Wks 1–8)
Stage 1  SHADOW      agent drafts silently; human answers; drafts scored
                     vs human replies — promote at ≥70% "would-send" over 100 drafts
Stage 2  ASSISTED    agent drafts → owner approves (the MVP hero flow);
                     concierge monitors escalations only
Stage 3  MVP-LIVE    owner runs it; ops does daily 10-min health check per tenant
(Post-MVP: graduated AUTO per HRM-12)
```

Rollback rule: 2 bad incidents (wrong fact sent / missed escalation) in a week → back one stage, incident → golden cases, retry after fix. Every stage change logged + owner informed honestly ("ab AI draft karega, aap approve karenge").

## 8. Ops tooling & metrics (manual until instrumented)

Phase-0 scoreboard (spreadsheet until PRD-07 metrics land, then Grafana): per-tenant response-time p50/p95, messages/day, NEW-QUESTION rate (should trend ↓), escalation rate, owner-edit rate in Stage 1–2 (proxy for the ≥70% acceptance exit metric), weekly pulse score. Review in the same weekly ritual.

## 9. Development/execution plan

| Week | Deliverables |
|---|---|
| 1 | ICP list of 30; demo staging tenant built; agreement + consent drafted (counsel pass) |
| 2 | 15 demos booked; first 3 partners signed; SOP v1 + rota live |
| 3 | 5 partners onboarded (checklist §3); cockpit in daily use; scoreboard running |
| 4–7 | Full concierge operation; weekly ritual + partner calls; FAQ counts on track |
| 8 | **Phase-0 gate:** 5+ partners served through our pipes; <2 min p50 during hours; 8 weekly ritual notes in vault; ≥ 60 golden cases sourced from real traffic |
| 9–13 | Stage-1 SHADOW per tenant as agent stabilizes; scoring vs human replies |
| 14–15 | Stage-2 ASSISTED rollout tenant-by-tenant; concierge shrinks to escalation monitoring |
| 16 | **MVP gate:** all partners Stage 2+; ops load < 1h/day/tenant; exit metrics measured from events |

## 10. Acceptance criteria (P0)

- [ ] 5–10 partners live under signed agreements with consent + DPA-lite on file.
- [ ] 100% of concierge replies flowed through the cockpit (spot-audit vs Gateway logs — zero personal-phone replies).
- [ ] 8 consecutive weekly ritual notes exist; NEW-QUESTION rate declined ≥ 50% from Week 3 → Week 8 per pack.
- [ ] Every tenant's Stage-1→2 promotion is backed by the 100-draft ≥70% scorecard.
- [ ] One full rollback executed cleanly at least once (drill if reality doesn't provide one).
- [ ] Partner exit path tested: one mock offboarding runs export+delete end-to-end.

## 11. Risks

| Risk | Mitigation |
|---|---|
| Concierge quality drifts from agent constraints | Prime directive + reply tagging + spot audits; improvisations flagged in ritual |
| Founder time consumed by ops | ≤ 3 partners/person cap; ops hire by Week 3 if funnel converts |
| Partners expect magic in Week 2 | Agreement sets Phase-0 expectations explicitly; weekly call keeps the narrative honest |
| A partner churns mid-program | Recruit 8 to keep 5; exit path clean so churn ≠ crisis |
