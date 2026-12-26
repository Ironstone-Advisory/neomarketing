# ADR-NAM-0002: Public repository, licence swap and layout

Status: Accepted. Date: 2026-12-26. Decider: Rob Tyrie. Supersedes decision 4 of [ADR-NAM-0001](ADR-NAM-0001-licence-and-use-case.md).

## Context
ADR-NAM-0001 planned a private repository that would go public after its first Compass gate. The repository was instead created public on 2026-12-26, with a one-line README and a CC0 public-domain dedication.

## Decisions
1. The repository stays public. Every file in it is therefore publication.
2. CC0 is replaced by the licences ADR-NAM-0001 chose: MIT for code (`LICENSE`) and CC BY 4.0 for documentation (`LICENSE-docs`).
3. Every new or changed file gets a dated Bullshit Compass gate record in `docs/compass/` before it is added.
4. The layout keeps prose at the root and in `docs/`, and gives each planned body of work its own top-level folder: `rfcs/`, `adapters/` and `packs/`. Each planned folder holds a README that says it is empty until its first gated file arrives.
5. Folders for `spec/`, `workflows/`, `packages/`, `experiments/`, `evals/` and `article/` are added only when they have content, so the map never runs ahead of the work.

## Consequences
- Nothing was published under CC0 except the one-line README, which this change replaces.
- Contributions come under the licence of what they change: MIT for code, CC BY 4.0 for documentation. This clarifies ADR-NAM-0001, whose consequences name MIT alone.
- A reader can tell from the README's repository map which paths hold work and which are planned.
