# System context and layers

## Context
NeoMarketing sits between the people who plan and approve marketing, the ad platforms that sell placements inside AI assistants, and the systems where sales happen.

```mermaid
flowchart LR
  P[Responsible people<br/>owner, marketing leader, compliance lead] -->|approve mandates and gates| NM
  subgraph NM[NeoMarketing]
    L[Loop agents] --> G[Action gateway]
    L --> LED[(Ledger)]
    G --> LED
    V[(Privacy vault)]
  end
  G -->|adapters, MCP| AP[Ad platforms]
  G -->|adapters, MCP| CS[Consent store]
  G -->|RFC-0002 hand-off| CRM[NeoCRM or another CRM]
  CRM -->|outcome events| LED
  MM[Marketing Mapper<br/>connected component] -->|market map and brief| L
  B[Buyer in an AI assistant] -->|clicks an ad, starts an inquiry| AP
```

- **Inside:** the loop agents, the action gateway, the ledger and the privacy vault.
- **Outside, reached through adapters:** ad platforms, consent stores, CRMs, analytics and the advertiser's systems of record. MCP (Model Context Protocol) is the intended interface. RFC-0001 defines the adapter contract.
- **Connected but distinct:** [Marketing Mapper](../../components/marketing-mapper/README.md) turns a market into a map and a marketing brief before the loop starts. It is its own component, with its own method, and feeds the loop's Plan stage. It is also a worked example of the architecture: the same principles, evidence rules and gates, applied to research instead of campaigns.

## Layers
NeoCRM defines seven logical layers and two cross-cutting planes. NeoMarketing uses the same frame so the two systems can share contracts.

| NeoCRM layer | In NeoMarketing |
|---|---|
| 1. Presentation | The [views](views.md): simple mode, marketing leader's console, strategist, operator, producer, compliance |
| 2. Agent | The loop's [agents](agents-and-authority.md), each a versioned definition with an owner, grants and a budget |
| 3. Business logic and orchestration | The [loop](loop.md): fixed stages, human gates, compliance pack checks |
| 4. Data access and context | Minimum-necessary reads from the ledger, the vault and adapters |
| 5. Hybrid data storage | The [ledger](ledger-and-evidence.md) (append-only events) and the [privacy vault](privacy-and-data-ownership.md) (personal data, deletable) |
| 6. Integration and ecosystem | [Adapters](adapter-model.md) to ad platforms, consent stores and CRMs |
| 7. Infrastructure and resilience | Tenancy, keys, metering, retries and kill switches |
| Plane: canonical semantics | [Core objects](../domain/objects.md), reusing NeoCRM's where they exist |
| Plane: governance and control | Grants, the action gateway and receipts ([RFC-0003](../../rfcs/RFC-0003-grants-gateway-and-receipts.md)); compliance packs ([RFC-0004](../../rfcs/RFC-0004-compliance-pack-interface.md)) |

## Packaging
The specification can be delivered three ways, in this order: as a plugin of draft-only skills that people run in an AI assistant ([RFC-0006](../../rfcs/RFC-0006-marketing-plugin-packaging.md), [`plugin/`](../../plugin/README.md)); as a reference implementation against the mock adapter; and, after a pilot, as a service. Only the first has started, and it is a draft.
