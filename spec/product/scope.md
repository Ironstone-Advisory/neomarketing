# Scope, users and non-goals

## In scope
The loop from campaign plan to recorded outcome, for advertisers who buy ads inside AI assistants and need evidence for every step: plan, build, publish, monitor, optimise, capture, qualify, hand off, follow up, remarket and learn. See [the loop](../architecture/loop.md).

The first worked domain is insurance distribution, because it is regulated, licensed and evidence-heavy. The design is meant to carry to other regulated advertisers.

## Users and the jobs they hire it for

| User | Job |
|---|---|
| Owner of a small agency | Get qualified leads from chatbot ads without hiring a media buyer, compliance officer or engineer |
| Marketing leader | Run a team: goals against actuals, budget, approvals, workload, experiments |
| Strategist | Know which conversation themes and funnel layers work, and what to test next |
| Campaign operator | Keep campaigns running inside policy and budget |
| Compliance lead | Prove what ran, who approved it, what consent covered each contact |
| Licensed producer | Receive a lead with its story and record what happened in one tap |
| Engineer | Connect ad platforms, CRMs and consent stores through declared contracts |

## Non-goals
- **Not an ad network or a lead seller.** Every lead belongs to the advertiser that paid for the ad. Media spend goes from the advertiser to the platform, never through NeoMarketing.
- **Not a CRM.** NeoCRM keeps the relationship. NeoMarketing hands off to it ([RFC-0002](../../rfcs/RFC-0002-lead-hand-off-with-neocrm.md)).
- **Not a quoting or advice engine.** The qualifier asks questions and routes. A licensed person quotes, advises and binds. Nothing here decides coverage, eligibility or suitability.
- **Not a replacement for the ad platform's own optimisation.** The platform runs the auction. NeoMarketing works on everything around it.
- **Not legal advice.** Compliance packs record rules and evidence. Each rule needs counsel review before use.

## Operating modes
- **Self-run.** The advertiser's own people hold the gates.
- **Agency-run.** A marketing agency the advertiser hires runs the agents. The delegation still comes from the advertiser, and gates that carry a licensed duty stay with the advertiser's licensed people.
