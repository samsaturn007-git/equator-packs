---
type: kpi
pack: retail
status: draft
version: 0.1.0
---

# Retail Pack KPIs

| KPI | Target (MVP exit) | Source |
|---|---|---|
| First response | < 2 min, 24/7 | msg.received → msg.sent |
| Draft acceptance | ≥ 70% with ≤ 1 edit | action.decided (had_edit) |
| Leads captured | every buying-intent thread produces a lead note | crm.update_lead executions |
