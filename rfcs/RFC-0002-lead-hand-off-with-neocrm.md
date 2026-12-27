# RFC-0002: Lead hand-off with NeoCRM

| | |
|---|---|
| Version | 0.1 |
| Status | Draft. Not accepted, not implemented. NeoCRM's side is a definition, not started |
| Date | 2026-12-27 |
| Author | Rob Tyrie, Ironstone Advisory |
| Depends on | RFC-0001, RFC-0003, RFC-0005 |
| Meets | NeoCRM WF-MKT-010 Inbound Qualification Booking and Handoff; WF-SH-007 Typed Handoff and Seam Recovery |

## 1. Purpose
Define the event that carries a qualified lead from NeoMarketing to a CRM, and the events that come back, so that the hand-off is never assumed to have worked.

## 2. The hand-off event

```json
{
  "handoff_id": "ho_...",
  "schema_version": "0.1",
  "tenant": "adv_orchard_desk",
  "lead": {
    "lead_id": "lead_...",
    "party_ref": "vault token, never personal data",
    "consent_ref": "con_...",
    "qualification": {"line": "home", "jurisdiction": "example", "timing": "within 30 days", "answers_ref": "vault token"},
    "enrichment": [{"field": "property_type", "value_ref": "vault token", "source": "src_...", "epistemic": "observed"}],
    "score": {"value": 0.72, "reasons": ["asked about rented unit cover", "problem-aware conversation theme"], "model_version": "..."},
    "conversation_theme": "renting out part of a house",
    "campaign_lineage": ["pc_parent", "pc_child"],
    "routing": {"producer": "person_...", "licence": "lic_...", "reason": "licensed for line and jurisdiction; available"}
  },
  "sent_at": "2026-12-27T00:00:00Z",
  "expires_at": "2026-12-27T04:00:00Z"
}
```

## 3. Events that come back

| Event | Meaning |
|---|---|
| `handoff.received` | The CRM stored it. Not acceptance |
| `handoff.accepted` | A named producer accepted the lead |
| `handoff.declined` | Declined, with a reason |
| `handoff.expired` | No acceptance before `expires_at` |
| `outcome.recorded` | contacted, quoted, won, lost, with time and source. Until one arrives, the outcome is pending |

A received hand-off is not an accepted one. An acknowledgement is not ownership. A queue receipt is never relabelled as a producer's acceptance.

## 4. Seams
- **Unknown acknowledgement:** retry with the same `handoff_id`; never create a second lead.
- **Expired:** route again or return to follow-up, recorded as a new event.
- **Consent withdrawn after sending:** a `consent.withdrawn` event follows the hand-off, and the CRM must suppress contact.
- **Duplicate inquiry:** the second inquiry links to the first lead; it is not a new lead.

## 5. Where the schema lives
Here, versioned. NeoCRM pins a version. When a third repository needs it, it moves to a shared schema repository.

## 6. Open questions
- Should the score travel, or only its reasons, so the producer is not anchored on a number?
- What is the default expiry before a lead is routed again?
