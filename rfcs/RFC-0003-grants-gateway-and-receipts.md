# RFC-0003: Grants, the action gateway and receipts

| | |
|---|---|
| Version | 0.1 |
| Status | Draft. Not accepted, not implemented |
| Date | 2026-12-27 |
| Author | Rob Tyrie, Ironstone Advisory |
| Depends on | RFC-0001 |
| Follows | NeoCRM ADR-0005 (governed action), ADR-0014 (isolate credentials and action execution), ADR-0016 (time-bounded experimental write authority), ADR-0017 (fresh exact human authorisation for deletion) |

## 1. Purpose
Make every effect pass one path: propose, preview, check policy, approve, execute, verify, record.

## 2. Mandate
Approved by a named person. Holds: purpose, audience, total and daily spend limits, message library version, start and end dates, jurisdictions, stop rules, and the people who own each gate.

## 3. Grant

```json
{
  "grant_id": "grt_...",
  "mandate_id": "man_...",
  "agent": {"id": "optimiser", "version": "0.1.0"},
  "principal": "person_owner_1",
  "actions": ["budget.rebalance", "campaign.pause"],
  "effect_class": "reversible",
  "caps": {"per_action": 50, "per_day": 200, "currency": "USD"},
  "expires_at": "2027-01-10T00:00:00Z",
  "kill_switch": "ks_...",
  "revoked": false
}
```

Rules:
1. A grant never exceeds its mandate.
2. A grant for an `irreversible` effect names the approved content (script or template version) it may use, and nothing else.
3. Deletion is never granted. Each deletion needs fresh, exact human authorisation.
4. A grant expires. Renewal is a new grant.

## 4. The gateway
The only component that holds credentials. For each proposal it:

1. Checks the grant: valid, unexpired, unrevoked, action in scope, under caps.
2. Checks policy: compliance pack rules for the stage, consent at the moment of use, licence coverage.
3. Shows a preview where a gate requires a person.
4. Executes through the adapter, with an idempotency key.
5. Verifies the effect as the adapter declares.
6. Writes the receipt.

If any check is unavailable, it blocks. It never assumes yes.

## 5. Receipt
A ledger event of type `action.executed` or `action.blocked`, carrying the proposal, the grant, the policy checks and their results, the approval (if any), the adapter's native response and the verification result.

## 6. Tests the gateway must pass (planned)
Expired grant, revoked grant, over-cap action, withdrawn consent, unlicensed jurisdiction, replayed proposal, unknown verification, policy check unavailable. Each must block and leave a receipt. False blocks and false allows are counted separately.

## 7. Open questions
- Who may hold the kill switch besides the principal?
- How sampled human review of irreversible sends is sized.
