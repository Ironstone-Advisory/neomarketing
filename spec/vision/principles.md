# Principles

NeoMarketing takes NeoCRM's [principles](https://github.com/Ironstone-Advisory/neocrm/blob/main/spec/vision/principles.md) as given and adds three of its own. The table says what each borrowed rule means here.

| NeoCRM principle | What it means in NeoMarketing |
|---|---|
| NeoCRM owns meaning (principle 5); persistence is replaceable (principle 6) | Campaign, Audience, Consent, Lead and Outcome are defined once. Each ad platform maps to them through an adapter. |
| Models do not hold credentials or execute effects | Connecting an ad account lets agents read and propose. Spending, publishing and sending go through the action gateway ([RFC-0003](../../rfcs/RFC-0003-grants-gateway-and-receipts.md)). |
| Recommendation is not fact | Every analytic claim is labelled observed, inferred, hypothesis, unknown or conflict, a simplified mapping of NeoCRM's categories (see [ledger and evidence](../architecture/ledger-and-evidence.md#evidence-labels)). Attribution is a claim with its method attached, never a bare number. |
| Consent is purpose- and channel-specific (NeoCRM's Consent definition, OBJ-064, and principle 10 on minimum-necessary context) | A consent covers one advertiser, one purpose, named channels and a time window, and is checked at the moment of use. |
| Learning is governed | The optimiser proposes changes. It never rewrites its own limits. |
| Customer value constrains growth | The optimiser may not reward unwanted contact, pressure or unfair exclusion of a group. |
| Claims require scoped evidence | Synthetic conformance, human usefulness and business outcomes are kept apart. See the evidence ladder in [roadmap.md](../product/roadmap.md). |
| Transparent metering (NeoCRM ADR-0019) | Cost is estimated before an action and reconciled after it. |

## NeoMarketing's own three

1. **Simple by default, deep on demand.** The acceptance test: once its ad account is approved, a five-person agency approves a starter campaign and gets its first qualified lead without training. In simple mode the owner holds every gate and picks from a message library already approved by counsel. The marketing leader's console, the experiment designer and the policy editor sit one layer down.
2. **A fixed loop that methods extend.** The stages of the [loop](../architecture/loop.md) never change. A sales method, an insurer's co-op rules or a jurisdiction's compliance overlay add attributes and checks to stages. They never add stages.
3. **Platform independent by contract.** The core never calls an ad platform directly. The design goal: if a platform closed tomorrow, the ledger, audiences and history should keep working. The reference adapter is a mock; platform adapters are stubs from public documentation, at least two of them.

## And one rule for the repository
Nothing is published until the Bullshit Compass has run on it at least once. Gate records are in [`docs/compass/`](../../docs/compass/).
