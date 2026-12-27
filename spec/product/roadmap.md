# Roadmap and evidence

## The evidence ladder
NeoMarketing uses NeoCRM's seven rungs and keeps them apart: concept, specification, synthetic fixture, automated evaluation, live pilot, human evaluation, business outcome.

Today, 2026-12-27: the concept exists and the specification is in draft (this folder and the RFC drafts). Nothing above that rung exists. No code, fixtures, evaluations or pilot.

## Order of work

| Step | Rung | What it produces | Depends on |
|---|---|---|---|
| 1 | Specification | RFC-0001 to RFC-0006 accepted, each with its own Compass gate | This draft |
| 2 | Specification | JSON schemas for the objects and the hand-off event | RFC-0001, RFC-0002 |
| 3 | Synthetic fixture | Orchard Desk records: campaigns, inquiries, consents, hand-offs, outcomes | Step 2 |
| 4 | Automated evaluation | The mock adapter, the gateway and the ledger, with conformance tests: replay, duplicates, expired consent, withdrawn consent, unknown acknowledgement, over-cap spend | Steps 2 and 3 |
| 5 | Automated evaluation | The plugin's draft-only skills run against the fixture | RFC-0006, step 3 |
| 6 | Live pilot | One advertiser, one jurisdiction, one line of business, one ad platform | Steps 4 and 5, counsel review, a security review |
| 7 | Human evaluation | Licensed producers judge lead quality and hand-off completeness, blind to condition | Step 6 |
| 8 | Business outcome | Cost per accepted lead and per known outcome, over a full sales cycle, against the advertiser's own baseline | Step 7 |

## First experiment
Predeclared before any result is seen, on matched synthetic cases first:

- **Conditions:** a capable conventional process (people, rules, spreadsheets); an incumbent suite's own agentic workflow; the governed NeoMarketing loop.
- **Held constant:** inputs, permissions, policy changes, data freshness, budget and time limits.
- **Measured:** the four measures in the [README](../../README.md#what-would-settle-the-argument): lead acceptance rate, time to hand-off, unauthorised actions blocked, and outcome completeness. Also missing or duplicate records, worker effort and full cost.
- **Stress cases:** expired consent, duplicate events, unknown acknowledgement, rate limits, a revoked key, a rejected hand-off, a policy change mid-run, verification unavailable.
- **Stop rule:** the decision order in section 8 of the [white paper](../../docs/papers/can-only-agents-close-the-loop.md#the-test): a safety failure decides first, then three or more quality failures or cost more than 35% higher; the loop holds only if it is better at bounded cost or no worse at 15% or more lower cost. Boundary cases are in the [decision tests](../../docs/papers/can-only-agents-close-the-loop-decision-tests.md).

The paper's thresholds are proposed defaults. The accountable team confirms or changes them before results are seen. Synthetic results are design evidence only, never buyer validation.

## Open hypotheses
| ID | Hypothesis | What would settle it |
|---|---|---|
| H1 | First-party conversational leads are accepted and convert at a higher rate than shared marketplace leads | A cohort against the advertiser's own marketplace baseline |
| H2 | A ledger-driven experiment cadence shortens the time to a campaign that meets its cost target | Weeks to target cost per accepted lead, before and after |
