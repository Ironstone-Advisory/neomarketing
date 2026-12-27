# Agents and authority

AI agents do the work on behalf of responsible people. That one sentence decides most of the design.

## Agents
Each agent is a versioned definition with an owner, a purpose, tool grants, a budget and an autonomy level. Plain deterministic jobs (routing, deduplication, consent checks) are services, not agents.

| Agent | Job | Autonomy level | Human gate |
|---|---|---|---|
| Strategy author | Drafts plans and briefs from goals, the ledger and any Marketing Mapper brief | 2: draft and plan | Owner or marketing leader approves |
| Campaign generator | Drafts campaigns, variants and landing pages from the message library | 2 | Editor review |
| Compliance reviewer | Checks copy against pack rules, the platform policy version and required disclosures | 1: summarise and recommend | A compliance lead signs off |
| Publisher | Pushes approved campaigns through the gateway | 3: bounded, reversible | Budget grant |
| Monitor | Watches performance, disapprovals, policy changes and settings drift | 0: record and report | None |
| Optimiser | Rebalances budget and pauses losers within caps; proposes the rest | 3 within caps, 2 beyond | Anything beyond the grant |
| Experimenter | Designs tests, holdouts and stop rules | 2 | Owner approves |
| Qualifier | Talks with the inquirer after the click, says it is AI, enriches and scores | See below | Scripted bounds, live escalation |
| Follow-up | Sends sequences from approved templates under valid consent | See below | Template approval |
| Remarketer | Builds audiences from non-buyers with valid consent | 2 | Owner approves |
| Normaliser | Turns raw events into ledger facts and outcomes | 1 | None |
| Analyst | Answers questions from the views, labelling each claim observed, inferred, hypothesis or unknown | 1 | None |
| Operations supervisor | Watches approval queues, response-time breaches and workload | 2 | Marketing leader acts |

Levels follow NeoCRM's scale. NeoCRM version 0.1 supports levels 0 to 2 and keeps level 3 for experiments, reversible only.

## A deliberate departure from NeoCRM
A marketing loop needs bounded execution for five jobs. They are not alike, so they are not treated alike:

- **Reversible, level 3 under a grant:** publishing within an approved budget, rebalancing budget within caps, pausing ads. Each can be undone, and each runs under a scoped grant with a cap, an expiry and a kill switch.
- **Irreversible, never level 3:** live qualifier conversations and consented follow-up sends. A sent message cannot be unsent. These run only from content a person approved in advance (a script, a template), with a policy check at the moment of each send, rate caps, sampled human review and an immediate stop. The person approved the content and the rules; the agent chooses only when, within them.

## On behalf of
Every agent acts for a named, responsible person at the advertiser. That person grants the delegation, owns the gate and can revoke it. The ledger records actor (a person or an agent version), principal and grant on every event.

The same holds when a marketing agency the advertiser hires runs the agents. The delegation still comes from the advertiser, and gates that carry a licensed duty (compliance sign-off, anything said about coverage) stay with the advertiser's licensed people.

## Who holds the keys
Agents never hold credentials or call a platform. They propose. The action gateway checks the grant and policy, executes through an adapter, verifies the result and writes a receipt. Platform keys sit in a vault only the gateway can open. A key's own scope may be broad; grants, not the key, decide what is allowed. See [RFC-0003](../../rfcs/RFC-0003-grants-gateway-and-receipts.md).
