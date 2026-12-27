# Ledger and evidence

> There better be a log. There better be an audit trail. Governance, and then keeping logs of everything: I think that's going to save the world.
>
> Rob Tyrie, 2026-10-31

## Rules
- **Append-only and hash-chained.** A correction is a new event that points at what it corrects. Hash chaining makes tampering detectable; it does not make it impossible.
- **References, not personal data.** Events carry tokens that point into the [privacy vault](privacy-and-data-ownership.md). Deleting a person removes their vault record and key; the chain keeps its integrity.
- **Every event carries its context:** actor (a person or an agent version), the principal it acted for, autonomy level, grant, adapter and platform, platform policy version, timestamps, cost and an epistemic label.
- **Native data sits beside canonical data.** What each platform reported is kept next to the normalised value, with any mapping loss marked.
- **Retention follows the law, not the disk.** Each record type has a retention rule per jurisdiction, set in a compliance pack.
- **One chain and one key set per advertiser.** No advertiser's data can be read through another's tenant.

## Evidence labels
Every analytic statement carries one of five working labels, a simplified mapping of NeoCRM's six epistemic categories (Fact, Observation, Interpretation, Hypothesis, Unknown, Conflict): **observed** (read from a source; NeoCRM's Fact or Observation), **inferred** (derived, with the method; Interpretation), **hypothesis** (proposed, untested), **unknown**, and **conflict** (sources disagree; kept open, not resolved by choosing one). Attribution is always a claim with its method attached, never a bare number.

## Three kinds of receipt
Kept apart, because they mean different things:

1. **An observed event:** the platform or a system of record said this happened.
2. **An attribution claim:** a method says this outcome is credited to that campaign. Two claims are not two sales.
3. **An authority decision:** the gateway allowed or blocked an action, with the grant and policy it checked.

## Why a shared record
Specialist agents don't talk to each other directly. Each reads the shared record, adds what it knows and leaves the next one a cleaner picture. This is the blackboard pattern from Hearsay-II (Erman, Hayes-Roth, Lesser and Reddy, *ACM Computing Surveys*, 1980).

The object and event schemas are in [RFC-0001](../../rfcs/RFC-0001-core-objects-ledger-and-adapter-contract.md).
