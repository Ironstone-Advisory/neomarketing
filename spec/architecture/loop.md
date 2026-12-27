# The loop

Eleven stages, one ledger. Every stage writes to the ledger, and every new campaign starts by reading it. Each stage names its human gate, or says it has none; work between gates runs on its own inside the mandate. The stages never change; compliance packs and methods add checks to them.

| # | Stage | What happens | Human gate | NeoCRM definition reused |
|---|---|---|---|---|
| 1 | Plan | A strategy agent drafts goals, audience and budget split across funnel layers, starting from what the ledger says worked, and from a Marketing Mapper brief where one exists | The owner or marketing leader approves the mandate | WF-MKT-002 Campaign Brief and Goal Plan; WF-MKT-001 Audience and Contact Eligibility |
| 2 | Build | A generator drafts campaigns, variants and landing pages from the approved message library. Clone and evolve copies a winner with one declared change and its lineage | A compliance lead approves the copy, which is then locked and fingerprinted | WF-MKT-003, WF-MKT-004 content; WF-MKT-005 Brand Rights and Claims Review |
| 3 | Publish | The gateway pushes the campaign through an adapter and records the platform IDs, the copy fingerprint and the platform policy version in force | Spend must fit an approved budget | WF-SH-008 Governed Action Verification and Receipt |
| 4 | Monitor | Agents pull delivery, cost and conversion events and watch for disapprovals, policy changes and settings drift | None; findings raise alerts | WF-MKT-013 Weekly Growth and Channel Brief |
| 5 | Optimise | The optimiser shifts budget within caps, pauses losers and proposes variants and experiments | Anything beyond its grant | WF-MKT-006 Treatment Experiment Design; WF-MKT-007 Assignment Exposure and Holdout Audit |
| 6 | Capture | The click lands on the advertiser's page or an in-platform form. Consent is recorded for that one advertiser, purpose and channel | Consent text approved in advance | WF-SH-003 Consent and Contact Safety |
| 7 | Qualify | A qualifier says it is AI, asks about need, line, jurisdiction and timing, enriches the inquiry with what marketing knows and scores it with reasons. It never quotes or advises | Scripted bounds; live escalation to a person | WF-MKT-010 Inbound Qualification Booking and Handoff |
| 8 | Hand off | The lead goes to a producer licensed for that jurisdiction and line, with its story attached. The producer accepts or declines | The producer's acceptance | WF-MKT-010; WF-SH-007 Typed Handoff and Seam Recovery |
| 9 | Follow up | Inquiries not ready to buy get a consent-aware sequence from approved templates. Opt-outs, quiet hours and caps are checked at send time | Template approval | WF-SAL-008 Consent Aware Follow Up; WF-MKT-011 Intelligent Marketing Follow |
| 10 | Remarket | Non-buyers with valid consent feed new audiences | The owner approves the audience | WF-MKT-008 Adaptive Journey Recommendation |
| 11 | Learn | A normaliser turns contacts, quotes, wins and losses into ledger outcomes, and the next plan starts from there | None | WF-MKT-012 Campaign Performance and Attribution; WF-SH-009 Outcome and Learning Capture |

NeoCRM's workflow IDs are from its catalogue at commit b6a688e. All are definitions with implementation status NotStarted. Reuse here means reusing the definitions, not running code.

## A funnel made of conversations
The design assumes ads inside assistants are matched mainly to the conversation, so the funnel layers are conversation types, not demographics. Each adapter declares how its platform actually matches.

- **Problem-aware:** "Do I need different insurance if I rent out my basement?"
- **Comparing:** "Best home insurance for a 1950s house."
- **Ready:** "Get a home insurance quote today."

Each layer gets its own creative, landing page and qualifier depth. Personal segmentation happens after the click, where it can be precise and where fairness rules apply.

## Where it stops
At the producer's first contact. Quoting, binding and servicing stay in the advertiser's sales tools, and NeoMarketing reads their outcomes back. That makes the hand-off its most important output: a lead that arrives with campaign lineage, conversation theme, answers, score reasons and consent evidence, so the call starts with why this person clicked.
