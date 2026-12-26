# Production gap: from demo to production

Rob's estimate, not yet tested: a demo of NeoMarketing takes a weekend; running it for one agency in one state is a quarter of work; running it across five jurisdictions is a company. Here an agency means any insurance agency or brokerage, such as the fictional Orchard Desk. This page says why. Every line is an estimate, not a measurement.

## Where it stands
On the seven-rung evidence ladder (concept, specification, synthetic fixture, automated evaluation, live pilot, human evaluation, business outcome), NeoMarketing has a concept and the outline of a specification. No code, fixtures, evaluations or pilot exist.

## Easy: days
- Generate ad copy and creatives.
- Call an ad platform's campaign API in a sandbox.
- Run the loop end to end on a mock adapter.
- Score a lead with a model.
- Build a dashboard.

## Hard: months
- Getting the closed sale back from the agency's management system, weeks after the inquiry.
- Consent evidence that would survive a regulator's audit.
- Routing leads only to producers licensed in the right state or province.
- Ad platform policy changes and ad review breaking live campaigns.
- Honouring delete requests against an append-only ledger. This is why the planned privacy vault (RFC-0005) sits outside the ledger.
- Keeping agent autonomy inside grants, spend caps and a kill switch.
- Separating tenants, metering cost per action and catching model drift.
- Naming the accountable person for every agent action.

## What running it for real would take
- A synthetic fixture and an automated evaluation for every stage of the loop.
- One live pilot: one agency, one state, one line of business.
- Licensed producers judging lead quality, as the human evaluation.
- Cost per bound policy measured over a full sales cycle.
- Counsel sign-off on each jurisdiction pack.
- A security review that agencies will accept.
- A runbook, on-call cover and incident handling.
