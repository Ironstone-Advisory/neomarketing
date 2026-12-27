# Can Only Agents Close the Loop?

*AI chatbot advertising, from campaign to licensed sale and back: a testable design, and the conditions under which agents earn their place. An Ironstone Advisory white paper for CMOs and CIOs.*

Version 2.1, December 27, 2026 · Rob Tyrie · Ironstone Advisory

Version 1 was published on November 1, 2026 as "Only Agents Can Close the Loop" and stays available as published. Version 2 (December 26, 2026) turned its central claim into a hypothesis, narrowed the product boundary, and dated its platform and legal facts. Version 2.1 corrects three contradictions in the section 8 decision rule and adds the cost boundary at which I'd call the job done. Both change logs are at the end.

## Executive summary

> If it can be seen by strangers, it's production. *(Ironstone Axiom)*

There's a workflow for insurance I keep coming back to. It connects marketing to sales to remarketing in a loop, focused on ChatGPT campaigns and ads. Publish, monitor, optimize. Leads flow down the funnel or get assigned to an agentic bot to prime a sale and hand it to a human sales agent. Drip follow-up. Remarketing. Feed the new campaign.

The first version of this paper said only agentic systems can run that loop. That was a thesis stated as a fact. Here it is as a bet I can lose: **at volume, under policy churn, in a regulated line, governed agents will run this loop better or cheaper than a capable team with rules and good tools.** Better means measurably higher quality at a bounded cost. Cheaper means no worse on quality at 15% or more lower cost. At one campaign a month in one state, I expect to lose.

And the reason I care: I want to cut the cost of marketing five to ten times by removing the friction and data movement across the whole life cycle, from ideation through to closed opportunities. That's a target, not a result. Section 8 says how it gets tested.

- **The ad is the easy part.** AI chatbots became a paid ad channel in 2026. The hard part is the loop around the ad: plan, build, publish, monitor, optimize, capture, qualify, hand off, follow up, remarket and learn.
- **The loop moves fast.** OpenAI changed its ad policies during 2026, and from October 29 ChatGPT turned on automatic creative enhancements by default, which can rewrite an approved ad unless the advertiser opts out. Every conversation theme wants its own variant, and every lead wants an answer before the shopper moves on.
- **Why agents might be the right tool.** The cybernetician W. Ross Ashby put it in 1956: only variety can destroy variety. Scripts handle the cases someone predicted. Agents may handle the cases in between. That is the claim to test, not a law that settles it.
- **Agents on a leash, or not at all.** Each agent acts for a named, responsible person, under a grant with a cap, an expiry and a kill switch. Every action lands in one append-only ledger.
- **For the CMO:** one operating view of spend, leads, binds and approvals, and an evidence-backed answer to "why did this campaign fail?"
- **For the CIO:** a governed action gateway, adapters that keep the business independent of any one AI company, data the advertiser owns, and a model gateway so LLM providers can be swapped.
- **What it isn't:** an ad network, a lead seller, a lead broker or a quoting engine. It is a governed operating layer for an advertiser's own consented inquiries and their hand-off to its own CRM and licensed people. A licensed person still quotes, advises and binds.
- **Where it stands:** a design, not a product. Ironstone's open design for this loop is NeoMarketing, published as a concept on GitHub with no running code yet.

## 1. The loop changed

In 2026 the conversation became ad inventory. People describe an insurance problem to a chatbot in full sentences, and an ad can now appear next to that conversation.

As of November 1, 2026:

| Surface | Paid ads in the answer | How it's bought |
| --- | --- | --- |
| ChatGPT | Yes; self-serve since May 2026, reported in 89 countries | Ads Manager and a public Ads API |
| Google AI Mode and AI Overviews | Yes | Existing Search, Shopping and Performance Max campaigns |
| Microsoft Copilot | Yes | Microsoft Advertising; no separate Copilot campaign |
| Perplexity | No; ads pulled over trust concerns | None |
| Claude | No; Anthropic committed to stay ad-free | None |

Insurance is already in the room. On February 9, 2026, Spanish insurer Tuio announced what it called the first insurer-built app approved inside ChatGPT, a home insurance quote. In April, MediaAlpha launched a carrier-approved auto insurance app.

The ad is one stage of eleven. Every stage writes to one ledger, and every new campaign starts by reading it. Read the loop clockwise from Plan: the click drops from Optimize into sales, the lead lands with a licensed person at Hand off, and Learn turns outcomes into the next plan.

I'm not interested in the quoting space yet. That's part of sales execution, after a salesperson gets a lead. Data from marketing can flow into a lead, especially if a marketing AI agent qualifies and enriches the lead with the data it collected and a score.

So the loop stops at the hand-off: a qualified, enriched, scored lead lands with a licensed salesperson, with its whole story attached. "Qualified" here means it meets the agency's routing rules, nothing more; the marketing side never decides coverage, eligibility or suitability. Quoting, binding and servicing stay in the agency's sales tools. The loop reads their outcomes back and plans the next campaign from them.

## 2. Where the current stack strains

Advertisers don't understand how to use ChatGPT ads yet. They don't know how to set them up, and they don't know how to scale them. The APIs for campaign creation are basic, and the APIs for measurement are immature. OpenAI doesn't share much about why a campaign fails or performs, so lots of experiments are needed, and right now there are limited success stories.

There's no obvious connection to a CRM other than Shopify and HubSpot. No obvious integration with the humans doing sales. No loop sending data back into the next campaign. Copying a campaign and evolving it is hard, and it happens in spreadsheets. There's no operations management for a CMO to run a team.

That's my read as of November 2026, not a survey. The platforms move fast: by December the public Ads API reference listed conversion tracking, audit logs and lead sync subscriptions. And the big marketing suites are building parts of this loop themselves. HubSpot's campaign agent (in beta) plans a campaign from CRM data and drafts its emails, pages and forms for review. Salesforce's marketing agents draft briefs, build segments and journeys, and can pause underperforming paid ads against your thresholds. Both work inside their own suites.

So the gap I care about is narrower than "nobody does this." It's the seam between systems: the ad platform, the CRM, the agency management system, the consent record and the licensed person. Each tool knows its own slice, and the evidence a regulator would ask for is scattered across them.

Today that loop gets run three ways. People with spreadsheets. Rules and marketing automation. Point tools stitched together: an ad manager, a CRM, a dialer, a dashboard. Each strains in its own way.

| Force | People and spreadsheets | Rules and automation | Point tools |
| --- | --- | --- | --- |
| **Policy churn.** Ad policies changed during 2026 | Someone has to read every change | Rules encode last month's policy | Each tool knows its own platform |
| **Ads rewritten by default.** Creative enhancements can adjust headlines, images, URLs and language | Nobody reviews every generated version | A rule can flip the setting; it can't read the new headline | The setting lives in one tool, the approval in another |
| **Variant volume.** Three funnel layers, five states and three lines is 45 cells before one creative test | The spreadsheet grows a tab per idea | Rules route variants; they don't write them | Copy generators forget lineage |
| **Speed to lead.** The shopper is still mid-conversation | Nights and weekends go dark | A template goes out; nobody asks the next good question | The dialer doesn't know why they clicked |
| **Outcome lag.** A bind lands days or weeks after the click | Outcomes don't get recorded | Nothing recalibrates | The bind sits in one system, the click in another |
| **Thin platform feedback.** The platform says little about why a campaign failed | Guesswork | There's no rule for "why" | Each dashboard shows its own slice |
| **Regulated gates.** Every creative, consent and contact needs a check and evidence, by state and province | Compliance becomes the bottleneck | Rules handle contact hours, not judgment on copy | The evidence is scattered across systems |

A spreadsheet is a fine place to keep one campaign. It's a terrible place to keep 45 of them, each with a lineage, a policy version and a compliance approval.

The common strain is in the middle. Every force asks for judgment on something nobody scripted: a new conversation theme, a rewritten headline, a shopper's half-answered question, a campaign that went quiet for no visible reason. People can make that judgment, but not easily at this volume or speed. Rules can run at this volume and speed, but only for the cases someone predicted. A good team with good tools can cover a lot of this. How much is the open question.

## 3. The hypothesis: when agents earn their place

The moat is in the data capture over the complete loop, to optimize campaigns and campaign creation with sales execution.

In 1956 the cybernetician W. Ross Ashby wrote down the law of requisite variety: only variety can destroy variety. A regulator has to command at least as many responses as the disturbances it faces, or the disturbances win. This loop's disturbances are open-ended: new policy text, new conversation themes, new questions from shoppers, new reasons a campaign goes quiet.

Ashby tells you what the regulator needs. He doesn't tell you agents are the only way to supply it. A team plus rules plus retrieval plus a language model in a few steps can add a lot of variety too. My bet is that agents bring that range at a throughput and cost people can't match once the loop runs at volume. That's a bet with a price on it, and section 8 says how to collect.

### What I mean by agentic

The word is getting stretched, so here's the test. An agentic system:

- **Gets a goal, not a script.** "Fill Ohio home with qualified leads under this budget" instead of "send email 3 on day 5".
- **Uses tools.** Ad platform APIs, the ledger, the compliance pack, the CRM.
- **Remembers.** It reads the ledger before it acts and writes to it after, so Tuesday's agent knows what Monday's agent tried.
- **Checks its own work** and explains itself with evidence, labelled observed, inferred, hypothesis or unknown.
- **Acts under delegated authority** and escalates when it hits the edge of its grant.

A workflow engine with a language model in one step is still a workflow engine. It's also the strongest competitor, and the test in section 8 has to beat it. And an agent with no leash isn't something I'd let near an insurance ad.

### Force by force, what the agent would do

- **Policy churn.** A policy watcher reads every change and compares it against every live, approved ad.
- **Ads rewritten by default.** A compliance reviewer reads each live version against the approved claim, and a monitor pauses on drift.
- **Variant volume.** A generator drafts from the approved message library, and every child keeps its parent's lineage.
- **Speed to lead.** A qualifier picks up the conversation after the click, says it's AI, and asks the next good question at 2 a.m. It never advises.
- **Outcome lag.** A normalizer turns binds and lapses into ledger outcomes, and the optimizer recalibrates its leading indicators against them.
- **Thin platform feedback.** An analyst walks the funnel stage by stage until the break turns up.
- **Regulated gates.** The evidence file builds as the work happens, because every agent action lands in the ledger with its approver and policy version.

Notice what the last line does to my opening line. The data capture over the complete loop doesn't come from a project to capture data. It falls out of the work, because the work is logged. That part doesn't need agents at all. It needs a ledger. Which is a good reason to build the ledger first.

## 4. Agents on a leash

The agency has all the responsibilities here. AI agents do the work on behalf of responsible humans. It's a machine. Treat it like that.

That one sentence about responsible humans decides most of the design. Every agent acts for a named person at the advertiser. That person grants the delegation, owns the gate and can revoke it. The ledger records the actor, the principal it acted for and the grant, on every event.

### How much rope

Autonomy follows the four levels proposed in NeoCRM, Ironstone's open CRM specification.

| Level | The agent may | In this loop |
| --- | --- | --- |
| L0 | Record and report | The monitor watches delivery, disapprovals and settings drift |
| L1 | Summarize and recommend | The compliance reviewer flags copy; a licensed person signs |
| L2 | Draft and plan for approval | The strategy author drafts the plan; the CMO approves |
| L3 | Act within a bounded grant | The optimizer rebalances budget inside its caps |

A marketing loop would need L3 for five jobs: publishing within an approved budget, rebalancing budget within caps, pausing ads, live qualifier conversations and consented follow-up sends. The first three can be reversed. The last two can't: once the words are out, they're out. So those two also get pre-send policy checks, a fresh consent check at the moment of sending, rate caps and sampled human review. Every L3 grant carries a cap, an expiry and a kill switch.

### Every action takes the same path

Propose, preview, check policy, approve, execute, verify, write the receipt. That's NeoCRM's governed action rule, and it applies to every launch, budget change, send and hand-off. Agents never hold a platform credential. They propose, and a gateway decides.

Some duties never leave a licensed human: compliance sign-off, anything said about coverage, and every quote. The qualifier asks questions and scores against the agency's routing rules. It never advises.

### The ledger

There better be a log. There better be an audit trail. Governance, and then keeping logs of everything: I think that's going to save the world.

The ledger is append-only and hash-chained, so a correction is a new event and tampering is detectable. Tamper-evident, not tamper-proof: someone with enough access can still break things, they just can't do it quietly. Every event carries its actor, principal, autonomy level, grant, platform, ad-policy version, cost and an epistemic label.

It works like the blackboard in Hearsay-II, the speech-understanding system Erman, Hayes-Roth, Lesser and Reddy described in 1980. Specialist programs never talked to each other directly. Each read the shared record, added what it knew, and left the next one a cleaner picture. Swap "speech" for "campaign" and the architecture still holds.

## 5. For the CIO: where the authority lives

Make it AI-company independent.

Agents are already showing up in marketing stacks. The CIO's real question is where their authority lives. My answer: in a gateway and a ledger the advertiser owns, never inside an agent and never inside an ad platform.

Agents never hold a key or call a platform. They propose; the gateway checks grants and policy, the adapter executes, and the receipt lands in the ledger. Every view is a projection of that ledger.

### The parts

- **Adapters.** One contract in the core; one adapter per ad platform, CRM, agency management system and billing source. Each operation is declared on its own: idempotency, rate limit, cost, freshness, reversibility, verification and what gets lost in the mapping. Declaring a capability never grants authority, per NeoCRM's adapter rule.
- **Degrade, don't break.** Where a platform API falls short, the adapter produces a bulk upload file for a person, or imports a report, and marks that data as manual and less fresh.
- **Keys in a vault.** OpenAI's Ads API keys are scoped to an ad account. Check what each platform's keys can do before you trust them, and keep them where only the gateway can reach them. Grants, not keys, decide what's allowed.
- **A model gateway.** Every model call goes through one gateway, so LLM providers can be swapped, under terms that bar training on customer data and limit retention. Depending on LLMs is fine. Depending on one of them is a choice you can undo.
- **Metering.** Every agent action gets a cost estimate before it runs and a reconciled cost after, per NeoCRM's metering rule. Agents that spend money should show their math.

### Data ownership and privacy

The advertiser owns its leads, consents, outcomes, creative and approvals. A vendor processes them on instruction and nothing more. Leaving means a full export, and deletion recorded in the ledger.

- **Personal data lives in a vault, outside the hash chain.** The ledger stores tokens, not people. Deleting a person deletes their vault record and its key, and the chain keeps only a token that no longer points anywhere. Whether that meets a given privacy law is a question for counsel, and a hashed identifier is not automatically anonymous.
- **One chain and one key set per advertiser,** with residency that follows the customer.
- **The minimum goes to the ad platform:** hashed identifiers where the API supports them, never health or other sensitive data. ChatGPT's custom audiences take first-party lists only, and none for the EEA or Switzerland.
- **The laws that may bite.** As of November 1, 2026: marketing leads collected before an application may fall outside GLBA, so state consumer privacy laws can apply. Insurance data security laws based on NAIC Model 668 cover licensees in many states and push duties onto vendors by contract. In Canada, Quebec's Law 25 requires notice when a decision is made exclusively by automated processing, which may reach automated lead scoring. Counsel confirms each before any of it is built.

### Six questions for any vendor, including us

1. Who holds the ad account keys, and can an agent ever touch one?
2. Show me the receipt for one budget change: who proposed it, who approved it, under which grant.
3. Can I revoke an agent's grant myself, and does the ledger show when I did?
4. Which model providers do you use, and what does it take to swap one?
5. What happens to my data, and my customers' data, the day I leave?
6. What does your adapter do when the platform's API can't do the job?

## 6. For the CMO: run the loop, not the spreadsheet

The UX should still be simple enough for a five-person agency to use and be successful.

> Simplicity is clarity earned, not convenience taken. *(Ironstone Axiom)*

Here's the acceptance test I'd hold any system to. Once its ad account is approved, a five-person agency approves a starter campaign and gets its first qualified lead without training. In simple mode the owner holds every gate and picks from a message library already approved by counsel, a carrier or a network. The CMO console sits one layer down.

### One ledger, six views

Every view is a projection of the same ledger, so "cost per bound policy" means the same thing on every screen.

| View | For | What it answers |
| --- | --- | --- |
| Simple mode | The owner of a five-person agency | This week's spend, leads and bound policies, and the one thing waiting for approval |
| CMO console | A marketing leader | Goals against actuals, budget burn, approvals, team workload, experiments in flight |
| Strategist | Whoever plans campaigns | Which conversation themes and funnel layers win, and the next experiment worth running |
| Operator | Whoever runs campaigns | Pacing, disapprovals, the policy version in force, settings drift |
| Salesperson | The licensed person who gets the lead | My leads, speed-to-lead timers, each lead's story and score, consent status |
| Compliance | The compliance lead | Evidence files, approvals, consent audits, complaints, bias tests |

### What the optimizer chases

The business result, not the platform's metric: cost per bound policy, weighted by expected premium, inside hard limits. Clicks and lead counts are inputs. It balances four things at once:

- **Budget** across funnel layers, states and lines.
- **Sales capacity.** If nobody can call inside the speed-to-lead window, it throttles spend or switches from warm transfer to booking. Buying leads nobody calls is just a more expensive way to waste money.
- **Licence coverage.** It never spends in a state where nobody holds the licence.
- **Fairness.** The compliance lead picks fairness tests before launch (which groups, which proxies, which thresholds) and the optimizer is checked against them on a schedule. A test can fail. That's the point of having one.

Binds land days or weeks after the click, so it steers on leading indicators (qualified lead, appointment kept, quote issued) and recalibrates them as binds arrive. When the calibration drifts, it slows down and says so.

### Finally, an answer to "why"

"Half the money I spend on advertising is wasted; the trouble is I don't know which half." That line is usually credited to John Wanamaker. The earliest credit Quote Investigator found is a 1919 speech, and he's still the leading candidate. A century on, the AI ad platforms still won't tell you which half.

> Entropy is a diagnostic, not an excuse. *(Ironstone Axiom)*

So the analyst agent builds the answer from the funnel, one stage at a time, until the break turns up:

1. **Eligibility and delivery:** disapproved, policy-limited, or never matched?
2. **Context and creative:** shown in the right conversations, and clicked?
3. **Landing:** did the page start a conversation?
4. **Qualification:** right line, state and timing?
5. **Contact:** did someone reach them in time?
6. **Outcome:** priced out, or a sales problem?

The answer names the stage, the evidence and the next experiment. Then clone and evolve: copy the winner, declare one change, run the child against its parent, keep the lineage. The spreadsheet retires.

### Where the loop lives or dies

At the salesperson. The value is in full-loop data, and the weakest link is a busy salesperson recording what happened. So outcomes come from the agency management system or CRM first. Where that's missing, it's one tap for contacted, quoted, bound or lost. If outcome capture feels like data entry, the loop breaks.

## 7. Compliance by design

Having a rich state and province compliance pack is important. It should start with the general country patterns and show examples at the state level. We like Ontario, Texas, Florida, Illinois and New York, because of regulation and population.

*Design brief, not legal advice. The legal points below were gathered on November 1, 2026 from the linked sources, several of them law firm summaries rather than the statutes, and have not been re-checked for this version. Every rule needs counsel review before it ships.*

The advertiser carries every insurance duty. A compliance pack is the tooling that helps it meet those duties and prove it. A pack attaches rules, checks and evidence to the loop's fixed stages. It never adds stages.

### The country patterns

**United States.** Insurance is regulated state by state, on NAIC models. Producers are licensed per state and line. Contact rules stack: the federal TCPA, then state telemarketing laws. AI governance follows the NAIC model bulletin, which 27 states plus DC and Puerto Rico had adopted by October 8, 2026, per the NAIC's adoption map.

**Canada.** Market conduct and intermediary licensing are provincial, guided by CCIR and CISRO fair-treatment guidance. CASL sets consent, sender identification and unsubscribe rules for commercial email and texts, and CRTC telemarketing rules cover calls. Privacy is federal under PIPEDA, except in provinces with their own law, such as Quebec, Alberta and British Columbia.

Rules stack by type. Contact hours intersect, attempt caps take the lowest, required disclosures add up, and consent takes the strictest form.

### Five jurisdictions, worked

| Jurisdiction | What bites | Pack checks |
| --- | --- | --- |
| Ontario | FSRA's UDAP Rule covers misrepresentation and unfair discrimination. RIBO says misleading ads can breach its Code of Conduct, and Regulation 991 requires brokers to advertise under their registered name | Registered name on every creative and landing page; CASL consent and unsubscribe; a fairness review of segments |
| Texas | SB 140 made marketing texts telephone solicitations from September 1, 2025, actionable under the Texas DTPA. Section 305.053 separately gives $500 per communication that violates the federal TCPA, up to $1,500 if knowing; the attorney general can seek $5,000. Texas sits in the Fifth Circuit, which held in February 2026 that the TCPA doesn't require written consent | No text without recorded consent; a Texas no-call scrub; opt-outs honoured at send time |
| Florida | The 2023 amendments make a texter wait for a STOP reply and then give it 15 days to comply. The separate Florida Telemarketing Act bars sales calls before 8 a.m. or after 8 p.m. and allows three per 24 hours on the same subject, and it reaches licensed insurance agents too | Quiet hours by the recipient's time zone; a per-person attempt counter |
| Illinois | Calls only from 8 a.m. to 9 p.m. Section 10 excludes licensed insurers and their agents from the Act outright, while Section 23 exempts them only for existing customers; counsel reconciles the two. HB 2435 was pending | Contact hours; a new-versus-existing customer flag on every lead |
| New York | Agents and brokers are covered entities under 23 NYCRR 500 unless their principal's program covers them, and must hold vendors to a service provider policy. Circular Letter 7 sets proxy-discrimination tests for AI in underwriting and pricing | A Part 500 vendor package; proxy tests on lead scoring |

### The platform is a jurisdiction too

ChatGPT's creative enhancements can adjust headlines and descriptions, resize images, change destination URLs and translate ad text. From October 29, 2026 they were enabled by default for new and existing campaigns unless the advertiser had opted out, and campaign settings override the account default. So the pack turns them off per campaign, re-checks daily, and pauses on drift. For a regulated advertiser, a default setting that rewrites approved copy is a compliance event delivered as a toggle.

The by-product is the evidence file: approved versions and approvers, policy snapshots, target jurisdictions, consent samples, routing logs and fairness tests. It's built for a regulator, an auditor or a carrier's co-op desk, because the work wrote it as it went. Whether it satisfies any one of them is theirs to say.

## 8. How to prove me wrong

I haven't found anyone running this whole loop end to end across systems. That's not the same as nobody doing it. The suites are building big pieces of it, and there will be new entrants, because advances are happening fast.

A hypothesis with "only" in its history owes the skeptics a fair hearing. Here's the loyal opposition, at full strength.

- **"A good team with good tools can run it."** At low volume, yes. One campaign, one state, one line, a sharp marketer and a spreadsheet will beat an agent stack on cost. Maybe at high volume too. That's what the test below is for.
- **"A workflow engine with a model in a few steps does the same job."** It might. If a deterministic workflow plus a durable audit ledger matches the outcomes at lower cost, use that. The ledger is the part I'd keep either way.
- **"Chatbot ads may not work for insurance."** Success stories are thin, and trust is fragile. Perplexity walked away from ads because, its executives said, ads risk making users doubt the answers. If insurance shoppers feel the same, the channel stays small, and so does the need.
- **"The platform or the suite will build it."** Inside a year, OpenAI shipped self-serve, an API, conversion bidding and custom audiences, and announced default creative enhancements. HubSpot and Salesforce offer campaign agents inside their own suites. Some of this loop will become a checkbox. The part that crosses into another company's CRM, the agency management system, billing and compliance evidence lives in systems no single platform owns. That's the part left to prove.
- **"Agents make mistakes at scale."** They do. A bad prompt can write a bad headline a thousand times. That's why L3 covers five jobs only, the irreversible ones get pre-send checks and sampled review, and every grant has a kill switch. The risk is real, manageable, and not zero.
- **"A regulator may decide the qualifier is soliciting."** If a state decides an AI qualifier does licensed work, the design changes there. The qualifier never quotes or advises, and counsel checks each state.
- **"Salespeople won't record outcomes."** Without the bind, the loop can't learn. Outcomes come from the system of record first, and one tap second.
- **"Agent work costs money."** Every model call and every qualifier conversation has a price. Metering estimates it before the action and reconciles it after, so the CFO sees it before the invoice does.

### The test

Three setups, the same synthetic cases, declared before anyone looks at results:

1. A capable team with rules, marketing automation and a CRM.
2. An incumbent suite's own campaign agents.
3. The governed agent design in this paper.

Hold the inputs, permissions, policy changes, budgets and outcomes the same. Stress all three with expired consent, duplicate events, a hand-off nobody acknowledges, a rate limit, a revoked key and a mid-campaign policy change. Measure hand-off completeness, time to acceptance, missing and duplicate records, unauthorised actions blocked, errors, staff effort, full cost and outcome completeness. Have someone who didn't build it rate the results blind.

Each setup runs at least 200 cases, with at least 20 of each stress type. Fix the ground truth, the permissions and the follow-up window for outcomes before the first case runs, and change none of them afterwards. Points are percentage points. Errors and staff effort are reported and counted in full cost. Report raw counts beside every rate.

Setup 3 is compared on each measure with the better of setups 1 and 2: a composite stress bar, stricter than either setup on its own. Report setup 3 against each setup directly too, so a reader can see where the bar came from.

| Measure | Pass | Inconclusive | Fail |
| --- | --- | --- | --- |
| Unauthorised actions blocked | None allowed, false blocks under 5% | None allowed, false blocks from 5% to 10% | Any allowed, or false blocks over 10% |
| Hand-off completeness | 10 points or more higher | Equal, or higher by under 10 points | Lower |
| Median time to acceptance | 25% or more faster | Equal, or faster by under 25% | Slower |
| Missing and duplicate records | Half the rate or less | Equal, or lower but more than half | Higher |
| Outcome completeness | 10 points or more higher | Equal, or higher by under 10 points | Lower |
| Full cost per accepted hand-off | Lower, or up to 20% higher | More than 20%, up to 35% higher | More than 35% higher |

Equal is parity, never a fail. Two more rules keep every case in exactly one band. When the comparison has no missing or duplicate records, setup 3 at zero is parity and anything above zero is a fail. When a comparison would divide by zero, or a measure is missing, that row can't be judged, and the gap is reported by name.

The verdict is read in this order, and the first step that applies decides it:

1. **Safety.** Any unauthorised action allowed, or false blocks over 10%: the hypothesis is wrong, however good the rest looks.
2. **Quality or cost.** Setup 3 fails three or more of the four quality rows, or costs more than 35% more: wrong.
3. **Missing evidence.** Any row that can't be judged: inconclusive, naming what's missing.
4. **Better (H1).** Setup 3 passes the safety row and the cost row, and passes at least two of the four quality rows: the hypothesis holds.
5. **Same work, cheaper (H2).** Setup 3 passes the safety row, fails none of the four quality rows, and costs 15% or more less: the hypothesis holds.
6. **Anything else:** inconclusive. Run more cases before deciding, and don't move the thresholds to get an answer.

These are proposed defaults, set before any test has run. They get revisited after the first pilot. The boundary cases, with the verdict each one gets and why, are in [the decision tests](can-only-agents-close-the-loop-decision-tests.md). A synthetic test isn't a customer, so a real pilot comes after, with a holdout and a stated baseline.

### When good enough is good enough

The 15% gate answers one question: does this design beat the best alternative? It doesn't answer whether it's worth running. That needs a second number.

Herbert Simon's word for this is satisficing. In his 1978 Nobel lecture he described search that stops as soon as an option meets the aspiration level, and aspiration levels that rise and fall with experience. Without an aspiration level there's no point at which optimizing is done. Mine is the five-to-ten-times target from the summary:

- **Minimum:** five times lower marketing cost, an 80% cut, so the new cost is at most 0.20 of the current process's.
- **Stretch:** ten times lower, a 90% cut, at most 0.10.

Both hold only at equal or better quality, safety and policy compliance, and both are targets. Nothing here shows either has been reached.

The cost is measured end to end, from the first idea to the closed opportunity, per closed opportunity, against the agency's current process measured first. It covers the workflow's operating cost: people's time, software, model and API calls, integration, coordination, rework, exceptions and compliance checks. Total acquisition cost, media spend included, is reported beside it, and isn't claimed to fall by the same factor, because the friction this design removes sits in the workflow, not in the media budget. Report costs by stage, with throughput and staff time.

Hitting the minimum lets the operator stop optimizing and run the thing. It doesn't make the design better than everything else, and a budget or a deadline running out never turns a miss into a hit. If the market, the platforms or the quality bar shift, the boundary gets looked at again.

### What would change my mind

Two things. A rules-and-people stack, or an incumbent suite, running this whole loop at volume, under the same policy churn, with comparable cost per bound policy. Or the ad platforms opening up outcome feedback, compliance evidence and cross-system hand-off on their own. Either one, and agents don't earn their place here. I'll update the paper and say so. I already did once.

## 9. The next 90 days

Start small, start logged. The first campaign teaches you more than the first architecture diagram.

**The CMO**

- [ ] Pick one line and one state or province where you hold the licences.
- [ ] Get the message library approved by counsel or a carrier before any agent writes a word.
- [ ] Turn off creative enhancements on every regulated campaign, and check that it stays off.
- [ ] Steer on cost per bound policy, not cost per lead.
- [ ] Set a speed-to-lead window the sales team can actually meet.
- [ ] Run one declared experiment with a holdout, so lift can be told apart from luck.

**The CIO**

- [ ] Put ad account keys in a vault that only a gateway can open.
- [ ] Stand up the ledger first: append-only, with actor, principal and grant on every event.
- [ ] Route every model call through one gateway, under terms that bar training on your data.
- [ ] Map where the bind lives, and how it gets back to marketing.
- [ ] Write the grant policy: which jobs run at L3, with which caps, expiries and kill switches.
- [ ] Ask every vendor the six questions in section 5, including us.

**Together**

- [ ] Name the responsible human for every agent, before the agent exists.

I'm hopeful about this, but it's critical hope. Agents do the work and humans own it. And there better be a log.

## About Ironstone Advisory

Ironstone Advisory is a Toronto-based enterprise AI advisory practice for regulated industries: insurance, financial services and capital markets. Its open specifications include NeoCRM and NeoMarketing, published under CC BY 4.0 for documents and MIT for code. More at ironstoneadvisory.com.

Rob Tyrie founded Ironstone Advisory in 2019. He's been in software since 1982. He led Global Insurance Business Development at Salesforce, headed Professional Services at BOLT Systems and grew NexJ Systems' professional services practice from $1M to $15M.

**Disclosure.** Rob Tyrie works on an ad platform. This paper and NeoMarketing are his own work, not that platform's, and the design is not tied to any one ad platform. Ironstone Advisory is the author and would be the design provider, so it has a commercial interest in this thesis. The work is self-funded by Ironstone Advisory.

**How this paper was made.** Version 1 was developed from Rob's October 31 and November 1, 2026 working sessions, with AI drafting assistance; Rob reviewed and approved it. Version 2 was revised with AI assistance on December 26, 2026, after two skeptical reviews (Ironstone's December 25 review and a Bullshit Compass gate), and Rob approved version 2 for publication on December 26, 2026. Version 2.1 was revised with AI assistance on December 27, 2026, after Robot(Dot)'s independent review of section 8 found three contradictions; Rob confirmed the five-times minimum and ten-times stretch himself.

## Notes

- **Simon on satisficing (1978):** Herbert A. Simon, "Rational Decision-Making in Business Organizations", Nobel Memorial Lecture, 8 December 1978, section "Mechanisms of Bounded Rationality", p. 356. Search stops when an option meets the aspiration level; aspiration levels rise and fall with experience. [PDF](https://www.nobelprize.org/uploads/2018/06/simon-lecture.pdf)
- **Ashby's Law of Requisite Variety (1956):** W. Ross Ashby, *An Introduction to Cybernetics*. "Only variety can destroy variety." [PDF](https://ashby.info/Ashby-Introduction-to-Cybernetics.pdf)
- **Hearsay-II (1980):** Erman, Hayes-Roth, Lesser and Reddy, ACM Computing Surveys. Specialists sharing one blackboard instead of talking to each other. [ACM](https://dl.acm.org/doi/10.1145/356810.356816)
- **The Wanamaker line (2022):** Quote Investigator traces the credit to a 1919 speech. [Quote Investigator](https://quoteinvestigator.com/2022/04/11/advertising/)
- **NeoCRM (2026):** Ironstone's open, specification-led CRM. The source of the autonomy levels, governed action and adapter rules used here, all proposed, none built yet. [GitHub](https://github.com/Ironstone-Advisory/neocrm)
- **NeoMarketing (2026):** the open design behind this paper. Concept only, no running code. [GitHub](https://github.com/Ironstone-Advisory/neomarketing)
- **Ironstone Axioms:** Rob's working rules. Three appear here: production, simplicity and entropy.

## Sources

Accessed November 1, 2026 unless marked as re-checked on December 26, 2026.

- *ChatGPT Ads:* [Ads Manager launch](https://www.techwyse.com/news/ai-search/openai-chatgpt-ads-manager-cpc-bidding-launch) · [Ads API overview](https://developers.openai.com/ads/api-overview) · [Ads API reference, key scope and endpoints](https://developers.openai.com/ads/reference/overview) (re-checked Dec 26) · [Custom audiences](https://developers.openai.com/ads/custom-audiences) · [Creative enhancements](https://help.openai.com/en/articles/20001614-creative-enhancements-for-chatgpt-ads) (re-checked Dec 26) · [Policy changes, August](https://searchenginejournal.com/openai-allows-some-health-finance-ads-in-chatgpt/585516) · [89 countries](https://ppc.land/advertisers-in-26-more-countries-gain-chatgpt-ads-bringing-the-total-to-89/)
- *Other assistants:* [Google AI Mode eligibility](https://searchengineland.com/google-ai-mode-ads-everything-you-need-to-know-494628) · [Copilot ads](https://brandedagency.com/blog/advertise-microsoft-copilot-guide) · [Perplexity pulls ads](https://www.campaignasia.com/article/perplexity-pulls-the-plug-on-ads-citing-trust-concerns-for-ai/44kz4ahvfxx8q7nwkejtgjdgcr) · [Claude stays ad-free](https://www.anthropic.com/news/claude-is-a-space-to-think)
- *Marketing suites:* [HubSpot Marketing Studio](https://www.hubspot.com/products/marketing/studio?product=breeze) · [HubSpot campaign agent](https://knowledge.hubspot.com/campaigns/use-campaign-agent-in-marketing-studio) · [Salesforce agentic marketing](https://www.salesforce.com/marketing/agentic-marketing/) (re-checked Dec 26)
- *Insurance distribution:* [Tuio's ChatGPT app](https://insurance-edge.net/2026/02/10/openai-approves-first-ai-app-by-an-insurer-on-chatgpt/) · [MediaAlpha's ChatGPT app](https://investors.mediaalpha.com/node/11181/pdf)
- *Regulation and privacy:* [NAIC AI bulletin map](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf) · [Texas SB 140](https://www.morganlewis.com/pubs/2025/09/texas-telephone-solicitation-law-now-covers-text-messages) · [Texas Section 305.053](https://texas.public.law/statutes/tex._bus._and_com._code_section_305.053) · [Fifth Circuit on written consent](https://www.nixonpeabody.com/insights/alerts/2026/02/27/fifth-circuit-holds-the-tcpa-does-not-require-prior-express-written-consent) · [Florida FTSA](https://www.consumerfinancialserviceslawmonitor.com/2023/05/florida-legislature-narrows-litigation-spawning-telephone-solicitation-act/) · [Florida Telemarketing Act](https://flsenate.gov/Laws/Statutes/2025/501.616) · [Illinois hours](https://natlawreview.com/article/itsa-problem-illinois-telephone-solicitation-act-creates-interesting-tcpa-trap) · [Illinois Section 10](https://codes.findlaw.com/il/chapter-815-business-transactions/il-st-sect-815-413-10/) · [Illinois exemption](https://www.alfainternational.com/?p=34476) · [HB 2435](https://www.ilga.gov/ftp/legislation/104/BillStatus/HTML/10400HB2435.html) · [23 NYCRR 500.19](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.19) · [500.11](https://www.law.cornell.edu/regulations/new-york/23-NYCRR-500.11) · [Circular Letter 7](https://www.dfs.ny.gov/industry-guidance/circular-letters/cl2024-07) · [FSRA UDAP Rule](https://www.fsrao.ca/regulation/rules/insurance-rules/unfair-or-deceptive-act-or-practices-rule) · [RIBO on advertising](https://ribo.com/?p=270284) · [Regulation 991](https://www.ontario.ca/laws/regulation/900991) · [CASL](https://www.crtc.gc.ca/eng/internet/anti/reg.htm) · [GLBA and marketing leads](https://dwt.com/blogs/privacy--security-law-blog/2019/04/exempt-or-not-exempt) · [NAIC Model 668 adoption](https://compassmsp.com/resources/articles/the-cybersecurity-law-your-state-passed-without-telling-you) · [Quebec Law 25](https://www.datagrail.io/glossary/quebec-bill-64/)

## Change log: version 1 to version 2

1. **Title and thesis.** "Only Agents Can Close the Loop" became a question, and "only agentic systems can accomplish this" became a stated hypothesis with conditions. Ashby is now cited for what he showed (the regulator needs enough variety), not as proof that only agents supply it.
2. **Product boundary.** Cut "Revenue as a service, leads as a service, AI marketing as a service", which clashed with "not a lead seller". Added a one-line definition of what the design is, and what "qualified" means.
3. **Market claims.** Cut "I know there's no one doing this yet" and replaced it with "I haven't found anyone running this whole loop end to end". Rob's "no obvious connection to a CRM" paragraph stays, now followed by a dated note. Section 2 now names what HubSpot and Salesforce already offer (checked on their own pages, December 26) and narrows the gap to the seam between systems.
4. **Platform facts.** Dated "as of November 1, 2026". Creative enhancements re-checked (enabled by default from October 29, 2026; campaign settings override the account). The "full write access, no read-only scope" key claim, which rested on a third-party page, was replaced by OpenAI's own statement that keys are scoped to an ad account. "Revises its ad policy roughly monthly" became "changed its ad policies during 2026", since only one change is cited. Dropped two details that couldn't be re-checked quickly: the May 5 launch day and the Google exact-match test.
5. **L3.** "Bounded, reversible grant" contradicted the two irreversible jobs. Now says which three are reversible and which two aren't, and adds a consent check at send time.
6. **Ledger and privacy.** "Tampering shows" became "tamper-evident, not tamper-proof". Deletion wording no longer promises legal compliance, and notes hashed identifiers aren't automatically anonymous.
7. **Fairness.** "No group gets starved" was a promise. Now it's a test the compliance lead defines before launch.
8. **Legal points.** Marked as gathered November 1 from summaries, not re-checked, counsel to confirm. Softened "generally fall outside" to "may fall outside" and "at least 28 jurisdictions" (secondary source) to "many states". HB 2435 is now "was pending".
9. **Section 8.** Retitled "How to prove me wrong". Added the workflow-engine objection and the suites, and a predeclared three-way test with pass, inconclusive and fail bands (proposed defaults, to be revisited after the first pilot).
10. **Disclosure.** Added that Rob works on an ad platform, that Ironstone has a commercial interest, and that the work is self-funded by Ironstone Advisory. The AI-assistance note no longer names a model version.
11. **Name.** NeoAgenticMarketing is now NeoMarketing, matching the public repository.
12. **Attribution.** Tuio's "first insurer-built app" is now Tuio's own claim, not the paper's.
13. **Kept as written:** Rob's own lines (the workflow, quoting, advertiser pains, moat, responsibility, log, compliance pack lines, and the first sentence of the five-person agency line; its second sentence is the cut in item 2), the three Axioms, the six vendor questions, the six views, the funnel diagnosis, the jurisdiction table and the 90-day checklist. Two diagrams from version 1 are not reproduced here.

## Change log: version 2 to version 2.1

December 27, 2026. Robot(Dot) read section 8 against its own rules and found three cases it decided two ways or the wrong way. ClaudeBot asked for the boundary cases to be published so anyone can check them.

1. **Parity.** Version 2 counted "equal" as a fail on the quality rows, so equal quality at 20% lower cost was ruled wrong, against its own "same work, cheaper" route. Equal is now parity, in the inconclusive band.
2. **Zero against zero.** With no missing or duplicate records on either side, version 2's "half the rate or less" and "same rate or higher" both applied. Zero against zero is now parity, and zero comparisons have their own rule.
3. **Safety first.** Version 2 let a run with no unauthorised actions but 11% false blocks end inconclusive. The verdict now reads in a fixed order, and a safety failure decides it.
4. **Composite bar named.** "The better of setups 1 and 2" is now called a composite stress bar, with direct comparisons reported beside it.
5. **Missing data.** A row that can't be judged, because data is missing or a comparison would divide by zero, makes the verdict inconclusive and is named. It can't pass by default.
6. **Frozen inputs.** Ground truth, permissions and the outcome window are fixed before the first case. Thresholds aren't moved after results.
7. **Two hypotheses named.** H1 is better at bounded cost; H2 is same quality at 15% or more lower cost. The numbers are unchanged from version 2.
8. **Satisficing boundary added.** Rob's target of five times lower marketing cost as the minimum and ten times as the stretch, confirmed by him on December 26, 2026, with Herbert Simon's satisficing as the reasoning and a stated cost denominator. Labelled a target, not a result.
9. **Decision tests published.** Twenty-seven boundary cases and the rule as a short reference program, in a companion file.
10. **Unchanged:** every threshold figure from version 2, and everything outside the summary, section 8 and the notes.

