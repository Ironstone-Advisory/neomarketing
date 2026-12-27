# NeoMarketing plugin

Draft-only skills for an accountable marketing loop on AI chatbot ads. Version 0.1.0. Untested: no skill has yet been run against the Orchard Desk fixture.

## What it does
Each skill does one job in the [loop](../../spec/architecture/loop.md) and hands a person a draft: a market map, a mandate, campaign variants, a claims review, an experiment design, a hand-off package, a diagnosis, a weekly pulse.

## What it never does
It publishes nothing, spends nothing, sends nothing and contacts no one. It never asks for credentials. It gives no coverage, eligibility or suitability advice. Those limits hold until the action gateway in [RFC-0003](../../rfcs/RFC-0003-grants-gateway-and-receipts.md) exists and passes its tests.

## Skills

| Skill | Use it to |
|---|---|
| [`market-map`](skills/market-map/SKILL.md) | Map a market and draft a marketing brief (Marketing Mapper) |
| [`loop-plan`](skills/loop-plan/SKILL.md) | Turn a goal and a brief into a mandate for a person to approve |
| [`campaign-build`](skills/campaign-build/SKILL.md) | Draft variants from an approved message library, with lineage |
| [`claims-check`](skills/claims-check/SKILL.md) | Review copy for claims, disclosures and pack rules before sign-off |
| [`experiment-design`](skills/experiment-design/SKILL.md) | Design a test with a holdout and a stop rule |
| [`handoff-pack`](skills/handoff-pack/SKILL.md) | Assemble a qualified lead's hand-off in RFC-0002 form |
| [`why-it-failed`](skills/why-it-failed/SKILL.md) | Walk the diagnostic chain to find where a campaign broke |
| [`loop-pulse`](skills/loop-pulse/SKILL.md) | Write the weekly view for the owner or marketing leader |

Tools are named by category; see [CONNECTORS.md](CONNECTORS.md).
