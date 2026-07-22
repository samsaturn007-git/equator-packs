# equator-packs — the Obsidian vault

The knowledge home of Equator (PRD-04): PRDs, decisions, runbooks, and the
**industry pack content** that `packc` compiles into versioned bundles the
agent runtime loads. This vault is authored by humans in Obsidian and
versioned with git — **no production service ever mounts or reads it**
(CI asserts this); production consumes compiled `pack@x.y.z` bundles only.

## Layout (PRD-04 §2.2)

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
| `60-golden/{pack}/` | Golden-set YAML scenarios (PRD-07; compiled by packc) |
| `schema/frontmatter.schema.json` | THE contract between authors and the compiler |

## Conventions

- Every pack note carries the frontmatter defined in `schema/frontmatter.schema.json`
  (KNW-02). `packc` (arrives PRD-04 Week 3–4) validates on compile; CI blocks
  bundles with schema violations.
- Obsidian plugins: **obsidian-git, Dataview, Templater** — nothing else.
- Pack bundles version and deploy independently of platform code (PRD-01 §7).
- Update PRD version headers on every change.
