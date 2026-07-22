---
type: pack
pack: restaurant
status: draft
version: 0.1.0
language: hinglish
tags: [launch-pack]
---

# Restaurant Pack

The launch pack for restaurant/cafe design partners (PRD-10 PCK-*).

## Contents (fill during Phase 0 concierge — Weeks 3–8)

- `agents/support.md` — pack persona layered over the core persona (layer 2 of 7)
- `faqs/` — one note per FAQ cluster, captured from real concierge chats
  (tag replies `NEW-QUESTION` in the cockpit → they land here)
- `templates/` — WhatsApp template drafts (utility first; Meta approval via PRD-02)
- `kpis.md` — what "good" means for this pack (first-response, acceptance rate)

## Compile target

`packc` builds `dist/restaurant@x.y.z/` with instructions, skills,
templates/wa/*.json, kpis.json, tool-manifest.json (PRD-04 §4).
