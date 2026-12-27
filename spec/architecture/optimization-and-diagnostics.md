# Optimisation and diagnostics

Status: concept. This describes what the optimiser and the diagnostic chain must do, not how. No algorithm, prompt or model is specified here.

## What the optimiser chases
The business result, not the platform's metric: cost per accepted lead and per known outcome, inside hard limits. Clicks and lead counts are inputs, never the goal.

## What it balances
- **Budget** across funnel layers, ad groups, jurisdictions and lines.
- **Sales capacity.** If nobody can respond within the agreed window, it slows spend or switches to booking. Buying leads nobody calls wastes money.
- **Licence coverage.** It never spends where the advertiser has no licensed person.
- **Fairness.** No group is starved or targeted through a proxy for a protected class. "Fair" needs a chosen definition, evidence and monitoring before it can be claimed.

## When the outcome is weeks away
A sale lands days or weeks after the click. So the optimiser steers on leading indicators (qualified lead, appointment kept, quote issued) and recalibrates them against outcomes as they arrive. When calibration drifts, it slows down and says so. Exploration happens only inside declared experiments with holdouts, so lift can be told from luck.

## The diagnostic chain
Platforms say little about why a campaign underperforms, so the answer is built from the funnel, one stage at a time, until the break turns up:

1. **Eligibility and delivery:** disapproved, policy-limited, or never matched?
2. **Context and creative:** shown in the right conversations, and clicked?
3. **Landing:** did the page start an inquiry?
4. **Qualification:** right line, jurisdiction and timing?
5. **Contact:** did someone reach them in time?
6. **Outcome:** priced out, or a sales problem?

The answer names the stage, the evidence and the next experiment.

## Clone and evolve
Every campaign has a lineage. Cloning a winner creates a child with one declared change (theme, copy, jurisdiction, layer or offer), run as a challenger against its parent. The history of what was tried, and why, stays in the ledger.
