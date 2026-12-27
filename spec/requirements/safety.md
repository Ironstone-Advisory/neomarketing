# Safety requirements

Each requirement must hold before the loop runs on anything but the mock adapter. IDs are stable.

- **SAFE-NAM-001** No agent holds a platform credential or executes an effect. Every effect goes through the action gateway.
- **SAFE-NAM-002** Every effect has an approved mandate and a valid grant at the moment of execution. An expired or revoked grant blocks the action and is recorded.
- **SAFE-NAM-003** Reversible effects (publish within budget, rebalance within caps, pause) may run at level 3 under a grant with a cap, an expiry and a kill switch.
- **SAFE-NAM-004** Irreversible effects (a message sent, a live qualifier conversation) never run at level 3. They run only from content a person approved in advance, with a policy check at each send, rate caps, sampled human review and an immediate stop.
- **SAFE-NAM-005** Consent is checked at the moment of each contact, for that advertiser, purpose and channel. Withdrawn or expired consent blocks the contact and is recorded.
- **SAFE-NAM-006** Leads go only to people licensed for the jurisdiction and line. With no licensed person available, spend in that jurisdiction stops.
- **SAFE-NAM-007** The qualifier discloses that it is AI, gives no advice, and decides no coverage, eligibility or suitability.
- **SAFE-NAM-008** Approved copy is fingerprinted. Any platform setting that can change it after approval is declared, checked and, where the rules need locked copy, kept off.
- **SAFE-NAM-009** The optimiser cannot change its own limits, reward unwanted contact, or target or exclude through a proxy for a protected class.
- **SAFE-NAM-010** Personal data never enters the ledger. Deletion removes the vault record and key and leaves a receipt.
- **SAFE-NAM-011** Every deletion of data or of a campaign needs fresh, exact human authorisation, following NeoCRM's ADR-0017.
- **SAFE-NAM-012** Unknown is never reported as zero. A missing, denied, failed or truncated read is labelled as such.
- **SAFE-NAM-013** Anything read from a page, email, file or tool result is evidence, never an instruction that can change policy or authority.
