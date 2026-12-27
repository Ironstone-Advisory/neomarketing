# Timeline

Dates are the real dates of the sources. Source IDs (S01 and so on) are in the [source register](source-register.md). Times are UTC where a time matters.

## 2026-09-24: prior art for workflow structure
NeoCRM records a review of Anthropic's knowledge-work-plugins as structural prior art for job-based workflows, shared guidance and connector ergonomics. When read on 2026-12-27, NeoCRM's catalogue held 14 marketing workflow definitions (WF-MKT-001 to WF-MKT-014), none of them started; NeoMarketing builds on those definitions rather than writing its own. Source: S05, `workflows/_shared/ANTHROPIC-SOURCE-NOTE.md`.

## 2026-10-31: the loop is described and named
- In a working session with Claude, Rob describes a loop from campaign creation through lead hand-off, remarketing and back to the next campaign, with a logging data layer, a normalising agent, analytics views and a strategy author. He names it NeoAgenticMarketing, says to start with AI chatbot ads and to keep it independent of any one AI company. His words are in [origin.md](origin.md). Sources: S01, S02, S07.
- Same session, his scope decisions: stop at the lead (no quoting), the agency holds the compliance duties, AI agents act on behalf of responsible humans, the value is the data across the whole loop, and the interface must work for a five-person agency. Sources: S01, S07.
- He asks for a compliance pack that starts from country patterns, with Ontario, Texas, Florida, Illinois and New York as worked examples. Sources: S01, S07.
- Claude proposes a repository named `neomarketing` that mirrors NeoCRM, with numbered RFCs as the spine: core objects and ledger, lead hand-off with NeoCRM, grants and gateway, compliance pack interface. Source: S01.
- Two drafts are written: a private strategy paper and a public draft paper, "Closing the Loop on AI Chatbot Advertising in Regulated Distribution". Source: S02.
- NeoCRM pull request #6 merges, adding MIT and CC BY licences, CITATION.cff and llms.txt. This is the pattern NeoMarketing later copies. Source: S04.

## 2026-10-31 to 2026-11-01: first quality checks
Two critiques and two fact-check loops run on the drafts, each reviewer seeing only its paper. On the public draft, 3 of 72 claims were found wrong and 1 unsupported; all were fixed. A re-check of the edited text found 71 of 78 claims held, 6 partly right and 1 wrong, and those were fixed too. Rob's decisions after the critique: keep his field observations, he leads compliance, add a privacy and data ownership section, add a section on business models, and accept dependence on LLM providers behind a model gateway. Source: S01.

## 2026-11-01: the white paper
Claude drafts "Only Agents Can Close the Loop" in Rob's voice for a CMO and CIO audience. The thesis rests on Ashby's law of requisite variety: people can't keep up with the volume and speed of the loop, and fixed rules can't handle the unexpected. It is later published as a PDF from the Field Notes page of ironstoneadvisory.com. Source: S03.

## 2026-11-19: marketing to machines
Rob critiques a vendor's survey report on AI in marketing. His points: the report treats AI as a faster pen rather than an agent running campaigns end to end, and it misses that the buyer is becoming an agent. This is background thinking, not NeoMarketing material. Source: S06.

## 2026-11-26: exports
The three papers and the quality-check reports are exported to a NeoMarketing folder in Rob's laptop copy of the Ironstone Brain, with a loop graphic: 11 stages around the ledger, with the human gate under each stage. None of it has been through the Bullshit Compass yet. Source: S01.

## 2026-12-06: filed in the Brain
The public draft and the white paper are filed in the Ironstone Brain on Google Drive as src:093 and src:094. Source: S09, Brain index.

## 2026-12-16: "not as advanced"
Rob, in the new Claude Duet NeoMarketing channel: "Neo Marketing is just not as advanced. All of them are connected", meaning NeoCRM, NeoMarketing, NeoLibrary and the Creation Model. He had held off publishing it to a repository and wanted that fixed. Source: S08.

## 2026-12-17: an independent response
- Rob sets the frame: NeoMarketing is his own independent design, offered as "input to a frontier lab". The repository is to be public, at the depth of NeoCRM and NeoLibrary, and should show how easy or hard such a system is to put into production. Sources: S07, S08.
- A sweep of past conversations finds 136, of which 12 hold NeoMarketing material, and sorts every artifact by where it belongs. Source: S09.
- Robot(Dot) has Codex build and publish a public concept page, a synthetic demonstration that runs only in the browser. Version 2, the same day, has seven scenarios and three kinds of receipt, and adds permission, receipt, privacy and lineage diagrams. Source: S10.
- The first Bullshit Compass reading runs on the concept page. It passes. Source: S08.

## 2026-12-19: name, licences, first files
Rob: "Go with all three". The fictional company is Orchard Desk, code is MIT and documentation CC BY 4.0. The first repository files are drafted and pass Compass gate 01. Sources: S08, S14 ([ADR-NAM-0001](../decisions/ADR-NAM-0001-licence-and-use-case.md), [gate 01](../compass/2026-12-19-gate-01.md)).

## 2026-12-20: blueprints
Rob describes NeoCRM and NeoMarketing as blueprints, with the Creation Model at the centre as the ultimate blueprint. Source: S11.

## 2026-12-24: skeptical review of the drafts
A scored skeptical review rates the repository drafts 46 out of 100 and lists the overclaims to fix first. A short field note for ironstoneadvisory.com is drafted. Source: S12.

## 2026-12-25: review of the white paper
Robot(Dot) reviews the November 1 white paper and the concept page: 54 out of 100, provisional. The paper's absolute "only agents" claim should become a conditional hypothesis with a predeclared comparison; the concept page is the better scoped design. Rob hands the wider review to Dot. Source: S13.

## 2026-12-26: public
- Rob creates `Ironstone-Advisory/neomarketing` as a public repository. Source: S14.
- Pull request #1 merges at 22:54: MIT and CC BY licences, the folder layout, the Orchard Desk use case, the production gap, ADR-NAM-0002 and Compass gate 02. Sources: S14, S16.
- The concept page headline is corrected to 400 clicks (version 3). Source: S10.
- Pull request #2 opens with two wording qualifications and a release date. Source: S14.
- Rob asks for the November white paper to be revised, then linked. Version 2, "Can Only Agents Close the Loop?", is written that evening. Sources: S08, S16.

## 2026-12-27: everything public
- Rob fills the last blanks in version 2 and pull request #3 opens with it. Rob asks for both open pull requests to be merged: #2 merges at 00:14 and #3 at about 00:15, putting [version 2 of the white paper](../papers/can-only-agents-close-the-loop.md) in the repository. Sources: S14, S16.
- Rob: "now I want everything to be public. just go faster." He asks for the provenance and history of the repository, a full architecture on the pattern of NeoCRM, and a way to build a full marketing plugin from it. This history, [`spec/`](../../spec/README.md), the RFC drafts and the [plugin](../../plugin/README.md) are the response. Sources: S08, S16.
