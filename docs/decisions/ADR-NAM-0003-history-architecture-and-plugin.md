# ADR-NAM-0003: History, architecture, plugin and Marketing Mapper

Status: Proposed, for Rob Tyrie to accept by merging. Date: 2026-12-27. Decider: Rob Tyrie.

## Context
On 2026-12-27 Rob asked for the repository's provenance and history, a full architecture on the pattern of NeoCRM, and a way to build "a full plug-in for marketing" from it, adding: "now I want everything to be public". He also said Marketing Mapper is "a component of neo marketing. an example of the architecture in action too", "connected but distinct".

## Decisions
1. **History is public.** `docs/history/` holds a dated timeline, Rob's original description of the loop and a register of every source, public or private, named honestly.
2. **The specification lives in `spec/`,** shaped like NeoCRM's, reusing NeoCRM's definitions wherever one exists. It is a draft at version 0.1.
3. **RFC-0001 to RFC-0006 exist as drafts.** The plan in `rfcs/README.md` named five; a sixth, plugin packaging, is added. Four-digit numbers stay.
4. **The plugin starts draft-only.** `plugin/neomarketing/` holds a manifest and eight skills that draft and never act. Propose and governed modes wait for RFC-0001 and RFC-0003 to be accepted and tested.
5. **Marketing Mapper is a component, not core.** It lives in `components/marketing-mapper/`, feeds the loop's Plan stage through a typed brief, and is the worked example of the architecture in action.
6. **Irreversible effects are never level 3** (NeoCRM's bounded, reversible execution level). Sends and live qualifier conversations run only from content a person approved in advance, with a check at each send. This tightens the October 31 draft, which put them at level 3.
7. **"Everything public" has three limits:** other parties' confidential information, anything from Rob's employment, and private commercial strategy stay out. Optimisation and diagnostics are described as requirements, not algorithms or prompts.

## Consequences
- This extends ADR-NAM-0002 decision 5, which allows a folder only when it has content, to `spec/`, `components/`, `plugin/` and `docs/history/`. `workflows/`, `packages/`, `experiments/`, `evals/` and `article/` are not added yet.
- The README's repository map and evidence boundary change to match. The evidence ladder position does not: the specification is in draft, and nothing runs.
