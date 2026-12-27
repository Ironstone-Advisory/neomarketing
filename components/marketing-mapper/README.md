# Marketing Mapper

Status: concept. A developed idea, not a product. Nothing here is built.

Marketing Mapper applies the [Ironstone Market Map Method](https://www.ironstoneadvisory.com/what-we-do/ironstone-methods/market-map-method) (Rob Tyrie, method guide dated October 25, 2026) through an agentic workflow. It is listed on Ironstone Advisory's [agentic systems page](https://www.ironstoneadvisory.com/what-we-do/agentic-systems) beside NeoCRM and NeoLibrary.

Rob Tyrie, 2026-12-27: Marketing Mapper is "a component of neo marketing. an example of the architecture in action too", "connected but distinct".

## Why it is a component and not part of the core
The loop starts at Plan, with a goal and an audience. Marketing Mapper works before that: it finds out who is in the market, who controls the buying decision and which routes in are worth testing. It can be run without the loop, and the loop can run without it. When both run, its brief is the strongest input to Plan.

It is also the clearest worked example of the architecture, because it uses the same parts on a smaller, lower-risk job: agents that draft, a ledger of sources, evidence labels, a human gate, and one bounded test at the end.

## The method, as the workflow runs it
The five steps are the method's own, in its order:

| Step | What the agents do | Evidence rule | Human gate |
|---|---|---|---|
| 1. Market mapping | Identify participants and how they relate: manufacturers, parent companies, brands, direct sellers, distributors, dealers, installers, retailers and adjacent categories | A company list is only a starting point | Owner confirms the boundary: one offer, one buyer segment, one geography |
| 2. Owned-media mining | Read what each organisation says about itself | Its claims are evidence of positioning, not proof | None |
| 3. External enrichment | Add independent and public evidence | Record source, date, confidence and unresolved conflicts | None |
| 4. Demand mapping | Identify buyer problems, buying triggers, influential people, channels and alternatives | An inference never quietly becomes a fact | Owner reviews the demand map |
| 5. Account penetration planning | Turn the map into an approach: decision-makers, the economic control point, decision timing, conversion capacity and campaign motions | Separate what was observed from what is proposed | Owner chooses the one test |

## Inputs
An offer, a geography and a buyer segment. Owned-media and public sources. For a pilot, approved customer information (bookings, follow-up, unresolved service requests) may inform learning, and customer data stays within agreed permissions.

## Outputs
- **MarketMap:** participants, relationships and the economic control point, each finding with its source.
- **MarketingBrief:** priority segments and accounts, buyer questions and objections, positioning opportunities, evidence needed to support claims, campaign options worth testing, research gaps, and one proposed bounded test.

The brief becomes an input to the loop's Plan stage. The test it proposes becomes a mandate only when a person approves it there.

## The pilot shape
One offer, one buyer segment, one geography. Build the map, choose a message and channel, test whether the resulting inquiries are relevant, and check whether sales can act on them.

The map is a decision aid, not a prediction that an account will buy.

## How it maps to the architecture

| Architecture part | In Marketing Mapper |
|---|---|
| Agents with owners and grants | Research agents at level 1 and 2: read public sources, draft the map and brief. No external effects |
| Ledger | Every finding is a sourced event; corrections are new events |
| Evidence labels | Observed, inferred, hypothesis, unknown, as in the core |
| Human gates | Boundary, demand map review, choice of test |
| Hand-off | The brief to Plan, as a typed object |
| Plugin | The `market-map` skill in [`plugin/`](../../plugin/README.md) |

## Worked example
See [example.md](example.md): the fictional brokerage Orchard Desk, synthetic throughout.
