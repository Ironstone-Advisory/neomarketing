# Privacy and data ownership

Design brief, not legal advice. The advertiser owns its customers' data. A vendor or operator processes it on the advertiser's instructions and nothing more.

## Who owns what

| Data | Owner | Vendor's role |
|---|---|---|
| Inquiries, consents, qualification answers, enrichment, scores | The advertiser | Processes on instruction; never resells or reuses for another advertiser |
| Outcomes (contacted, quoted, won, lost) | The advertiser | Processes on instruction |
| Campaigns, creative, message library, approvals | The advertiser | Hosts and versions |
| Anonymised benchmarks across advertisers | Shared | Only from advertisers that opt in, aggregated with minimum group sizes |

When an advertiser leaves, it gets a full export, and the deletion is recorded in the ledger.

## Design rules
- **Personal data lives in a vault, outside the hash chain.** The ledger stores tokens. Deleting a person destroys their vault record and key. Hashed identifiers are not treated as anonymous.
- **Residency follows the customer.** Retention is a rule per record type and jurisdiction, not one number.
- **Rights requests run on the advertiser's instruction:** access, correction and deletion, each with a receipt.
- **The minimum goes to ad platforms.** Conversion events carry hashed identifiers where the platform supports them, and never health or other sensitive data.
- **Enrichment comes only from licensed sources,** with provenance recorded. No protected attributes. No consumer-report data in marketing scores unless counsel clears it.
- **Automated decisions are disclosed** where a jurisdiction requires notice of decisions made by automated processing, which matters for automated scoring and routing.
- **Model providers are an accepted dependency,** behind the model gateway, under terms that bar training on customer data and limit retention.

The contract is [RFC-0005](../../rfcs/RFC-0005-privacy-vault-and-data-ownership.md).
