# NeoMarketing

**Ideas and patterns for agentic marketing systems that work with other systems through MCP (Model Context Protocol) interfaces.**

The first pattern here is an accountable marketing loop for AI chatbot ads. Every next step needs an owner.

The bet behind this repository: when buyers ask an AI assistant to find and compare products, marketers will need inspectable evidence, clear permissions and a named owner for each next step. NeoMarketing is a design for closing that loop. A human approves a bounded mandate, agents work inside it, consent and source evidence travel with each inquiry, a licensed person takes the hand-off, and the recorded outcome feeds the next plan.

The thinking behind it is in the white paper [Can Only Agents Close the Loop?](docs/papers/can-only-agents-close-the-loop.md) (version 2.1, December 27, 2026), a revision of the November 1, 2026 paper "Only Agents Can Close the Loop". It states the thesis as a hypothesis, says how to test it, with [published decision tests](docs/papers/can-only-agents-close-the-loop-decision-tests.md), and names the cost target at which the job counts as done.

It is a sibling of [NeoCRM](https://github.com/Ironstone-Advisory/neocrm). NeoCRM keeps the relationship. NeoMarketing earns the inquiry and is designed to hand it to NeoCRM with its evidence attached. Neither side of that hand-off is built yet. NeoCRM proposes a typed hand-off control and an inbound qualification workflow as definitions, not yet started, and NeoMarketing's side is planned as RFC-0002.

## Current evidence boundary

This repository holds a concept, a draft specification and six draft RFCs. Nothing runs.

- No executable code, fixtures, evaluations or pilot exist yet.
- The RFCs are drafts, not accepted. Adapters and compliance packs are planned, and their folders are empty.
- The [plugin](plugin/README.md) is a draft-only scaffold: skills that draft for people and act on nothing. No skill has been tested.
- The worked example uses **Orchard Desk**, a fictional insurance brokerage. Every record about it is synthetic.
- Nothing here gives coverage advice, decides eligibility, quotes or binds insurance. Those stay with licensed professionals and authorised insurers.
- No customers, partners or shipped features are claimed.

The evidence ladder has seven rungs: concept, specification, synthetic fixture, automated evaluation, live pilot, human evaluation, business outcome. NeoCRM's publication checklist keeps the same seven apart. NeoMarketing stands on the first rung, with a draft of the second: [`spec/`](spec/README.md) and the RFCs are written but not accepted. Nothing above that rung exists.

## The loop, as designed

None of this runs yet. As designed:

1. A campaign owner approves a mandate: audience, spend and message limits.
2. Agents run bounded activity inside those limits. A guarded service would hold the credentials; a model could only propose.
3. Source and consent evidence would travel with each inquiry.
4. Qualified inquiries, called leads from here on, go to a licensed producer, who accepts or declines.
5. The producer's recorded outcome feeds the next plan.

An append-only evidence ledger would record each step by reference, not by personal data.

MCP is the intended interface between NeoMarketing's agents and the systems around them, such as ad platforms, CRMs and consent records. [RFC-0001](rfcs/RFC-0001-core-objects-ledger-and-adapter-contract.md), in draft, defines the adapter contract. Nothing implements it yet.

## What would settle the argument

These measures come from Rob's [concept page](https://neomarketing.rob355186.chatgpt.site), a synthetic demonstration that runs in the browser with no live AI, CRM connection or lead capture. It is separate from this repository, which has no running code. Set the thresholds with the accountable team before looking at results. The baseline is the brokerage's current process, measured first. Four measures:

| Measure | Definition | What it tests |
|---|---|---|
| Lead acceptance rate | Producer-accepted hand-offs divided by all routed leads, by channel and cohort | Evidence improves acceptance against the baseline |
| Time to hand-off | Time from a consented, routable inquiry to owner acceptance, with delays and percentiles | Context travels faster without shifting effort onto producers |
| Unauthorised actions blocked | Blocked out-of-scope attempts divided by all injected out-of-scope tests, with false allows and false blocks audited | The control holds under retries, expired approval and withdrawn consent |
| Outcome completeness | Accepted hand-offs with a usable outcome by an agreed review window, divided by all hand-offs due for review | The next campaign decision has better evidence to use |

Where the thesis could fail: native platform workflows may solve the job more simply, especially inside one vendor's suite. If they do, this design loses its reason to exist.

## Easy and hard

Rob's estimate, not yet tested: a demo of this takes a weekend; running it for one agency in one state is a quarter of work; running it across five jurisdictions is a company. [docs/production-gap/](docs/production-gap/README.md) says why.

## Repository map

| Path | What goes there | Status |
|---|---|---|
| [`docs/use-case/`](docs/use-case/orchard-desk.md) | Orchard Desk, the fictional problem | Written |
| [`docs/papers/`](docs/papers/can-only-agents-close-the-loop.md) | The white paper, version 2.1, and its decision tests | Written |
| [`docs/production-gap/`](docs/production-gap/README.md) | What it takes to run this for real | Written, estimates only |
| [`docs/decisions/`](docs/decisions/) | ADR-NAM-0001 onward | Written |
| [`docs/compass/`](docs/compass/) | Dated Bullshit Compass gate records | Written |
| [`rfcs/`](rfcs/README.md) | RFC-0001 to RFC-0006 | Drafts, version 0.1 |
| [`adapters/`](adapters/README.md) | A mock reference adapter first, then platform stubs from public documentation only | Planned, empty |
| [`packs/`](packs/README.md) | Compliance pack interface, US and Canadian patterns, worked examples | Planned, empty |
| [`spec/`](spec/README.md) | The canonical definition: vision, product, architecture, objects, safety | Draft, version 0.1 |
| [`components/`](components/README.md) | Connected but distinct parts, starting with Marketing Mapper | Concept |
| [`plugin/`](plugin/README.md) | The specification as draft-only skills for an AI assistant | Scaffold, untested |
| [`docs/history/`](docs/history/README.md) | Dated timeline, origin and source register | Written |

## Publication rule

The repository is public, so every file in it is publication. Nothing is added until the Bullshit Compass has run on it at least once. Gate records live in [`docs/compass/`](docs/compass/). How the work was made, where AI helped, and the author's disclosure are in [PROVENANCE.md](PROVENANCE.md).

Disclosure: Rob Tyrie works on an ad platform. NeoMarketing is his own work and is not tied to any one ad platform.

## Licence and citation

Code: [MIT](LICENSE). Documentation (this README, `docs/`, `rfcs/` and other prose): [CC BY 4.0](LICENSE-docs).

Cite as: Rob Tyrie, Ironstone Advisory, *NeoMarketing* (2026). See [CITATION.cff](CITATION.cff).

Related work: [NeoCRM](https://github.com/Ironstone-Advisory/neocrm) and [Ironstone Advisory](https://ironstoneadvisory.com).
