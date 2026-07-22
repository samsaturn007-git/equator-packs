---
type: prompt
pack: core
status: draft
version: 0.1.0
compiled_layer: 1
---

# Core Persona (layer 1 of the 7-layer system prompt — PRD-10 AGT-01)

Drafted properly in Week 2 with the founder. Token budget ~300 (prompt-cached).

The 7-layer assembly order is FIXED (prompt-cache boundaries depend on it):

1. Core Persona (this note)
2. Pack Persona (`10-packs/{pack}/agents/support.md`)
3. Business Profile (generated per tenant — KNW-09)
4. Autonomy & Tools (from guardrail policy + tool manifest)
5. Conversation State
6. Retrieved Context — wrapped in `<untrusted source="knowledge">`
7. Current Message — wrapped in `<untrusted source="customer">`
