# RFC-0005: Privacy vault and data ownership

| | |
|---|---|
| Version | 0.1 |
| Status | Draft. Not accepted, not implemented |
| Date | 2026-12-27 |
| Author | Rob Tyrie, Ironstone Advisory |
| Depends on | RFC-0001 |

Design brief, not legal advice.

## 1. Purpose
Keep personal data out of the append-only ledger, so a person can be deleted without breaking the chain, and make ownership explicit.

## 2. Vault
- Holds personal data by token: `vault_ref`.
- One key set per advertiser. Records are encrypted per person.
- Deletion destroys the person's record and key, then writes a `vault.deleted` receipt to the ledger.
- Residency is set per record, following the customer.
- Retention is a rule per record type and jurisdiction, from the compliance pack.

## 3. Rights requests
Access, correction and deletion run on the advertiser's instruction. Each produces a receipt. A request the system cannot complete is reported as incomplete, never as done.

## 4. What leaves
- **To ad platforms:** the minimum for conversion measurement, hashed where supported, never health or other sensitive data.
- **To model providers:** through the model gateway only, under terms that bar training on customer data and limit retention.
- **To a CRM:** tokens and the fields the hand-off needs (RFC-0002).

## 5. Ownership
The advertiser owns inquiries, consents, answers, enrichment, scores, outcomes, campaigns and approvals. Cross-advertiser benchmarks exist only for advertisers that opt in, aggregated with minimum group sizes. On exit the advertiser gets a full export.

## 6. Open questions
- Can a hashed identifier ever be treated as anonymous? This draft says no.
- How long a deletion receipt is kept, and what it may say.
