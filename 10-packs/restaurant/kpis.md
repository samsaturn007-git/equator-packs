---
type: kpi
pack: restaurant
status: draft
version: 0.1.0
---

# Restaurant Pack KPIs

| KPI | Target (MVP exit) | Source |
|---|---|---|
| First response | < 2 min, 24/7 | msg.received → msg.sent |
| Draft acceptance | ≥ 70% with ≤ 1 edit | action.decided (had_edit) |
| Escalation rate | trend down after Week 2 of a tenant | escalate.to_owner events |
