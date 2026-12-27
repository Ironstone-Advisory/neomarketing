# RFC-0001: Core objects, ledger and adapter contract

| | |
|---|---|
| Version | 0.1 |
| Status | Draft. Not accepted, not implemented |
| Date | 2026-12-27 |
| Author | Rob Tyrie, Ironstone Advisory |
| Builds on | [spec/domain/objects.md](../spec/domain/objects.md), [spec/architecture/ledger-and-evidence.md](../spec/architecture/ledger-and-evidence.md), [spec/architecture/adapter-model.md](../spec/architecture/adapter-model.md) |

## 1. Purpose
Define the objects every other RFC refers to, the event that records them, and the contract any adapter must declare. MCP (Model Context Protocol) is the intended transport between agents, the gateway and adapters.

## 2. Objects
Objects NeoCRM already defines are used with NeoCRM's meaning. New objects are listed in the spec. Every object has:

- `id`: a stable identifier, unique within one advertiser's tenant.
- `tenant`: the advertiser.
- `version`: incremented on every change; old versions stay readable.
- `source`: where it came from (adapter, agent version or person) and when.
- `epistemic`: one of `observed`, `inferred`, `hypothesis`, `unknown`, `conflict`.

Personal data is never a field on an object. Objects hold `vault_ref` tokens (RFC-0005).

## 3. Ledger event
Every stage writes events of this shape. Field names are illustrative until the JSON schema is written.

```json
{
  "event_id": "evt_...",
  "prev_hash": "sha256 of the previous event in this tenant's chain",
  "hash": "sha256 of this event without the hash field",
  "tenant": "adv_orchard_desk",
  "occurred_at": "2026-12-27T00:00:00Z",
  "recorded_at": "2026-12-27T00:00:01Z",
  "stage": "publish",
  "type": "action.executed",
  "actor": {"kind": "agent", "id": "publisher", "version": "0.1.0"},
  "principal": "person_owner_1",
  "autonomy_level": 3,
  "grant": "grt_...",
  "adapter": {"id": "mock", "version": "0.1.0"},
  "policy_version": "platform policy version in force, if known",
  "subject": {"type": "PlatformCampaign", "id": "pc_..."},
  "native": {"note": "what the platform returned, unchanged"},
  "canonical": {"note": "the normalised value"},
  "mapping_loss": [],
  "cost": {"estimated": 0.0, "actual": 0.0, "currency": "USD"},
  "epistemic": "observed",
  "corrects": null
}
```

Rules:
1. Events are append-only. A correction is a new event with `corrects` set.
2. `prev_hash` chains events per tenant. Verification walks the chain.
3. `native` and `canonical` are both kept. `mapping_loss` lists what the canonical form could not hold.
4. No personal data in any field; use `vault_ref` tokens.

## 4. Adapter contract
An adapter is a manifest plus operations. The manifest follows NeoCRM's authority-neutral adapter manifests: it declares, it never grants.

Each operation declares:

| Field | Meaning |
|---|---|
| `name` | For example `campaign.create`, `campaign.pause`, `report.delivery`, `conversion.ingest`, `consent.read`, `handoff.deliver`, `outcome.read` |
| `effect` | `read`, `reversible`, or `irreversible` |
| `idempotency` | How a repeat call is detected and made safe |
| `rate_limit` | Declared limit, or `unknown` |
| `cost` | Per call, or `unknown` |
| `freshness` | How old the data can be |
| `verification` | How the gateway confirms the effect happened |
| `mapping_loss` | What the platform cannot express in canonical terms |
| `fallback` | What happens when the operation is unavailable, such as a bulk file for a person |
| `settings_that_change_approved_content` | Every platform setting that can alter copy, targeting or destination after approval |
| `documented_at` | The public documentation and the date it was read |

## 5. Conformance (planned)
An adapter conforms when, on the mock fixture: repeats are idempotent; a missing capability is reported as missing, never as zero; every effect produces a verifiable receipt; and declared fallbacks work.

## 6. Open questions
- One chain per tenant, or one per tenant and stage?
- Which hash and canonical serialisation, to keep verification portable across languages?
- How far the event schema should align with NeoCRM's audit events.
