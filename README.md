# Equator · Support knowledge packs

An Obsidian workspace for designing how a WhatsApp assistant should answer questions for restaurants and retailers. Each industry has its own support persona, response templates and operating metrics. Git keeps those decisions reviewable alongside the product requirements.

## Follow a change through the vault

1. Start with the [restaurant pack](10-packs/restaurant/pack.md) and open its [support persona](10-packs/restaurant/agents/support.md). Compare it with the [retail pack](10-packs/retail/pack.md).
2. Draft a note in the relevant pack. Check its metadata against the [frontmatter schema](schema/frontmatter.schema.json). The schema validates the metadata separately from the answer text.
3. Check the [knowledge layer plan](00-company/prds/PRD-04-Knowledge-Layer-Obsidian.md) for the intended build and publication process.

An example FAQ starts with this YAML frontmatter.

```yaml
---
type: faq
pack: restaurant
status: draft
version: 0.1.0
language: en
---
```

## Workspace

Open the repository root as a vault in Obsidian or browse the [product plans](00-company/prds/) on GitHub. The authoring conventions use Obsidian Git, Dataview and Templater. Update document versions when requirements change.

| Path | What |
|---|---|
| `00-company/prds/` | The 12 MVP PRDs — read PRD-00 first |
| `00-company/decisions/` | ADR-style decisions (mirrors platform `docs/adr`) |
| `00-company/runbooks/` | Concierge SOPs, incident runbooks (PRD-11) |
| `10-packs/{restaurant,retail}/` | Pack content: persona, FAQs, WA templates, KPIs |
| `20-skills/` | Reusable agent skills |
| `30-prompts/` | Core persona + tone presets (`tone/`) |
| `40-connectors/` | Connector notes & mappings |
| `50-experiments/` | Prompt/eval experiments |
| `60-golden/{pack}/` | Golden-set YAML scenarios (PRD-07; planned compiler input) |
| `schema/frontmatter.schema.json` | Metadata contract between authors and the compiler |

## Publication model

The design calls for `packc` to validate notes and produce independently versioned `pack@x.y.z` bundles. The [platform](https://github.com/samsaturn007-git/equator-platform) should consume the compiled bundle. The authoring vault stays outside the production runtime. This repository contains drafts, specifications and a schema. The compiler and release gates are planned work.
