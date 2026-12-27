# Adapter model

The adapter is how NeoMarketing stays independent of any one AI company. The core speaks one contract. Each external system gets an adapter that maps to it and says honestly what it can't do. This follows NeoCRM's [adapter model](https://github.com/Ironstone-Advisory/neocrm/blob/main/spec/architecture/adapter-model.md).

## Kinds of adapter
- **Ad platform:** create, edit, pause and report on campaigns; receive conversion events.
- **Consent store:** read and write consent evidence.
- **CRM:** deliver hand-offs and read outcomes (NeoCRM first, through RFC-0002).
- **System of record:** read outcomes where the CRM doesn't have them, such as an agency management system.
- **Model gateway:** every model call goes through one gateway, so providers can be swapped, under terms that bar training on customer data.

## The contract
Every operation is declared on its own, with: idempotency, rate limit, cost, freshness, reversibility, how the result is verified, and any mapping loss. Declaring a capability never grants authority. MCP is the intended transport. The contract is in [RFC-0001](../../rfcs/RFC-0001-core-objects-ledger-and-adapter-contract.md).

## Order of build
1. **Mock adapter** first. It is the reference. The loop must run end to end on it before any real platform is touched.
2. **Platform stubs** from public documentation only, for at least two ad platforms. Each declares what the platform offers on the date it was written, because ad platforms change features, limits and policies, and the date tells a reader how old the declaration is.

## Degrade, don't break
Where an API falls short, the adapter declares a fallback: produce a bulk upload file for a person, or import a report export, and mark that data as manual and less fresh. A missing capability is reported as missing, never filled in.

## Settings that change approved copy
Some platforms can rewrite, translate or redirect an ad after approval. An adapter must declare every such setting. The compliance pack sets it off per campaign where the rules require locked copy, re-checks it, and pauses the campaign on drift.
