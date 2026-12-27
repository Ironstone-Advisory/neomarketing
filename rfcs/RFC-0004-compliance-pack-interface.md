# RFC-0004: Compliance pack interface

| | |
|---|---|
| Version | 0.1 |
| Status | Draft. Not accepted, not implemented. No rules are published here |
| Date | 2026-12-27 |
| Author | Rob Tyrie, Ironstone Advisory |
| Depends on | RFC-0001, RFC-0003 |

Design brief, not legal advice. Every rule needs counsel review before it is used.

## 1. Purpose
The advertiser carries every regulatory duty. A compliance pack is tooling that helps it meet those duties and prove it. A pack attaches rules, checks and evidence to the fixed stages of the loop. It never adds stages.

## 2. What a pack covers
- **Platform rules:** eligibility, proof of licensing, permitted geography, and any setting that can change approved copy.
- **Advertising conduct:** misrepresentation rules, required disclosures, naming rules, attached to each creative version by jurisdiction.
- **Licensing and routing:** a lead goes only to a person licensed for that jurisdiction and line.
- **Contact and consent:** the national layer, then regional overlays, checked at send time.
- **AI use:** disclosure that the qualifier is AI, no advice, testing for proxy discrimination.
- **Vendor security:** what an advertiser needs to approve the system as a vendor.
- **The evidence file:** approved versions and approvers, policy snapshots, target jurisdictions, consent samples, routing logs, fairness tests and complaints.

## 3. The rule record

```json
{
  "rule_id": "rule_...",
  "pack": "example-country-pattern",
  "pack_version": "0.1.0",
  "jurisdiction": "country or region code",
  "citation": "statute, regulation or platform policy, with a link",
  "effective_from": "date",
  "applies_to": {"lines": ["home"], "channels": ["sms"], "stages": ["follow_up"]},
  "type": "contact_hours | attempt_cap | disclosure | consent_form | licensing | retention | locked_copy",
  "check": "machine-checkable condition",
  "evidence": "what the check must leave in the ledger",
  "counsel_reviewed_at": null,
  "status": "draft"
}
```

A rule with `counsel_reviewed_at` empty cannot be enabled for anything but the mock adapter.

## 4. How rules stack
Country pattern first; regional overlays add to it. Where rules overlap they merge by type, not by one blanket "strictest wins" rule:

| Type | Merge |
|---|---|
| contact_hours | Intersect the windows, in the recipient's time zone |
| attempt_cap | Take the lowest |
| disclosure | Add them all |
| consent_form | Take the strictest form (only consent forms merge this way) |
| retention (keep) | Keep for the longest period any rule requires |
| retention (delete) | Where a law requires deletion, delete at the earliest date it allows, unless another rule still requires keeping; that conflict goes to counsel |
| licensing | Do not merge: every applicable licence must be held |
| locked_copy | Do not merge: if any rule locks the copy, it is locked |

## 5. Planned packs
Country patterns for the United States and Canada, and worked examples for Ontario, Texas, Florida, Illinois and New York, chosen by Rob Tyrie on 2026-10-31 for regulation and population. They will be examples of the law, written from official sources with dates, not places the fictional Orchard Desk is said to operate.

## 6. Open questions
- Pack versioning when a law changes mid-campaign: pause, or finish under the old version with a record?
- Who signs off a pack: the advertiser's counsel, or a shared review the advertiser adopts?
