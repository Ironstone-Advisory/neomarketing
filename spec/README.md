# Specification

Status: draft, version 0.1, 2026-12-27. Nothing here is built. This folder is the canonical definition of what NeoMarketing is meant to be, in prose. The numbered [RFCs](../rfcs/README.md) turn parts of it into contracts.

It follows the shape of [NeoCRM's specification](https://github.com/Ironstone-Advisory/neocrm/tree/main/spec) so the two read as one body of work, and it reuses NeoCRM's definitions wherever one exists instead of writing a rival.

| Folder | What it defines |
|---|---|
| [`vision/`](vision/) | [Thesis](vision/thesis.md), [principles](vision/principles.md), [glossary](vision/glossary.md) |
| [`product/`](product/) | [Scope, users and non-goals](product/scope.md), [business models](product/business-models.md), [roadmap and evidence](product/roadmap.md) |
| [`architecture/`](architecture/) | [System context and layers](architecture/system-context.md), [the loop](architecture/loop.md), [agents and authority](architecture/agents-and-authority.md), [ledger and evidence](architecture/ledger-and-evidence.md), [adapters](architecture/adapter-model.md), [optimisation and diagnostics](architecture/optimization-and-diagnostics.md), [privacy and data ownership](architecture/privacy-and-data-ownership.md), [views](architecture/views.md) |
| [`domain/`](domain/) | [Core objects](domain/objects.md) |
| [`requirements/`](requirements/) | [Safety requirements](requirements/safety.md) |

How the pieces map to the RFCs:

| RFC | Built from |
|---|---|
| [RFC-0001](../rfcs/RFC-0001-core-objects-ledger-and-adapter-contract.md) | domain/objects, architecture/ledger-and-evidence, architecture/adapter-model |
| [RFC-0002](../rfcs/RFC-0002-lead-hand-off-with-neocrm.md) | architecture/loop (Hand off), domain/objects (Lead, Qualification, HandOff) |
| [RFC-0003](../rfcs/RFC-0003-grants-gateway-and-receipts.md) | architecture/agents-and-authority |
| [RFC-0004](../rfcs/RFC-0004-compliance-pack-interface.md) | architecture/loop (gates), requirements/safety |
| [RFC-0005](../rfcs/RFC-0005-privacy-vault-and-data-ownership.md) | architecture/privacy-and-data-ownership |
| [RFC-0006](../rfcs/RFC-0006-marketing-plugin-packaging.md) | the whole spec, packaged as a plugin |

Where this specification and the source drafts it came from disagree, this specification wins. The sources are listed in [docs/history](../docs/history/README.md).
