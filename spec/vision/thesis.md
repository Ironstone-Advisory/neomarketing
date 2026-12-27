# Thesis

## The bet
Buyers now describe their problems to AI assistants in full sentences, and some of those assistants sell ads next to the answer. When a buyer arrives from that conversation, the advertiser needs to know which ad, which message and which consent brought them, hand them to a person who can help, and learn from what happened next. Rob's view, from his October 31, 2026 notes: today much of that happens in spreadsheets, if at all.

NeoMarketing is a design for running that whole loop, from the campaign plan to the outcome a salesperson records, with one evidence ledger underneath it. The advertiser stays responsible. Agents do the work on behalf of named people, inside limits those people approve.

## The claim, stated so it can fail
Under high volume, ad policies that change often, and regulated hand-offs across several systems, a governed loop of agents and people will produce more producer-accepted leads with complete outcome records, at no more cost or risk, than a capable conventional process of people, rules and spreadsheets.

That is a hypothesis. The November 1, 2026 white paper stated a stronger version, that only agentic systems can run the loop. [Version 2](../../docs/papers/can-only-agents-close-the-loop.md), merged on 2026-12-27 and corrected as version 2.1, states it as above. The test is in [roadmap.md](../product/roadmap.md#first-experiment). If a capable conventional process matches the governed loop on the measures there, the claim fails.

## Problems the design targets
These come from Rob Tyrie's October 31, 2026 notes, restated as the problems the design is meant to solve. They are not offered as measured findings.

- **Setting up and scaling chatbot ad campaigns is hard,** and the campaign and measurement tooling is young.
- **Advertisers learn little about why a campaign failed,** so they need many experiments and a way to remember them.
- **Ads don't connect to the people who sell.** There is little link from the ad to a CRM, to sales automation or to the person who calls the lead.
- **Nothing flows back.** Outcomes rarely reach the next campaign. Copying a winning campaign and evolving it happens by hand.
- **A marketing leader has no operating view** of the team, approvals and workload.
- **Regulated advertisers have extra work:** approved copy, licensing, consent and records a regulator would accept.

## Where the value is
In the data captured across the complete loop, linked: what was made, what ran, who received the lead, and what happened next. The ad platform owns the auction. Everything around it, from strategy and creative lineage to consent evidence, hand-off and outcome, sits outside the platform, and that is where this design works.

## Where it could be wrong
- Native platform and marketing-suite workflows may solve the job more simply, especially inside one vendor's stack. HubSpot offers a [campaign agent](https://knowledge.hubspot.com/campaigns/use-campaign-agent-in-marketing-studio), in beta, and Salesforce offers [agents for campaign briefs, segments and journeys](https://www.salesforce.com/marketing/agentic-marketing/), each inside its own suite (vendors' own pages, checked 2026-12-26).
- Chatbot ads may not work for regulated products, and the channel may stay small.
- Salespeople may not record outcomes, and without outcomes the loop cannot learn.
- A regulator may treat an AI qualifier as doing licensed work, which would move the human earlier.
- A deterministic workflow with a good audit trail may do as well as agents at lower cost.
