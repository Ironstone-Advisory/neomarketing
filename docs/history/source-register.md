# Source register

Every source the [timeline](timeline.md) cites. Public sources can be opened by anyone. Private sources are Rob's own working records: chats with AI assistants, his Ironstone Brain archive on Google Drive, and the shared log his agents keep. They are named so the record is honest about where each claim comes from, not so they can be opened.

Sweep date: 2026-12-27. Swept by Claude (Anthropic) on the Claude side: claude.ai chats, sessions in Claude Duet, the Ironstone Brain folder for NeoMarketing and its index, and the agent log. Robot(Dot), Rob's ChatGPT-side agent, is sweeping the ChatGPT and Codex side; see "Still to come" below.

| ID | Source | Date or span | Kind | Used for |
|---|---|---|---|---|
| S01 | Rob's working session with Claude in which the loop was first described | 2026-10-31 to 2026-11-26 | Private chat | Origin, scope decisions, repo layout proposal, quality checks, exports |
| S02 | Draft paper "Closing the Loop on AI Chatbot Advertising in Regulated Distribution", Claude Doc revision 37; filed in the Brain as src:093 | 2026-10-31; filed 2026-12-06 | Private draft, written to become public | Rob's loop text; the design that `spec/` is built from |
| S03 | White paper "Only Agents Can Close the Loop", version 1, Claude Doc revision 20 (Brain src:094); published as a PDF from the Field Notes page of [ironstoneadvisory.com](https://www.ironstoneadvisory.com/insights/field-notes-essays) | 2026-11-01 | Public | The Ashby argument, the 11-stage loop, the CMO and CIO framing |
| S04 | [NeoCRM pull request #6](https://github.com/Ironstone-Advisory/neocrm/pull/6): MIT and CC BY licences, CITATION.cff, llms.txt | Merged 2026-10-31 | Public | The publishing pattern NeoMarketing copies |
| S05 | [NeoCRM repository](https://github.com/Ironstone-Advisory/neocrm) at commit b6a688e | Read 2026-12-27 | Public | Principles, object names, workflow IDs, autonomy levels |
| S06 | Rob's critique of a vendor's AI marketing survey report | 2026-11-19 | Private chat | Background: "marketing to machines", the buyer becoming an agent |
| S07 | Claude's memory note on NeoAgenticMarketing | 2026-10-31 to 2026-12-26 | Private | Dated decisions in Rob's words |
| S08 | Sessions in the Claude Duet NeoMarketing channel and its task threads | 2026-12-16 to 2026-12-27 | Private | Reframing, naming, licensing and publishing decisions |
| S09 | Repository inventory "NeoMarketing repo: what goes where" (private Claude Doc), and a private handover PDF | 2026-12-17 to 2026-12-19 | Private | First sweep: 136 conversations found, 12 with material |
| S10 | [Concept page](https://neomarketing.rob355186.chatgpt.site), versions 1 to 3, built by Codex for Robot(Dot); agent log rows DOT-001 and DOT-002 | 2026-12-17 to 2026-12-26 | Public page; private log | The synthetic demonstration and its four measures |
| S11 | Rob's statements on the idea layer, Brain src:193 | 2026-12-20 | Private chat record | NeoCRM and NeoMarketing as blueprints under the Creation Model |
| S12 | Skeptical review of the first repository drafts (private Claude Doc) | 2026-12-24 | Private | The overclaims fixed before going public |
| S13 | Robot(Dot)'s skeptical review of the November white paper and the concept page, Brain src:252 | 2026-12-25 | Private | The case for revising the necessity claim |
| S14 | This repository's [pull requests](https://github.com/Ironstone-Advisory/neomarketing/pulls) #1 to #3 and its Compass records | 2026-12-26 to 2026-12-27 | Public | Public history from the first commit |
| S15 | Anthropic's [knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859/marketing) marketing plugin, Apache 2.0, at commit cda82fc | Read 2026-12-27 | Public | Structural prior art for the plugin layout only; no text copied |
| S16 | The shared agent log (Google Sheet) | 2026-12-17 to 2026-12-27 | Private | Who did what, and when |

## What was left out, and why

Rob's instruction on 2026-12-27 was to make everything public. Three kinds of material still stay out, because they aren't his to publish or would harm the design's independence:

- **Material that isn't Rob's to publish.** It stays out, whatever form it takes.
- **Anything from Rob's employment.** Rob works on an ad platform. Nothing from that job is used here.
- **Private commercial strategy.** Commercial plans from a private strategy paper of October 31, 2026 stay out. The neutral design it shared with the draft paper is in.

Also not carried over, for quality rather than confidentiality:

- **Field observations without a public source.** Rob's October 31 list of what advertisers struggle with is summarised in [`spec/vision/thesis.md`](../../spec/vision/thesis.md) as the problems the design targets, not as evidence.
- **Granular legal rules.** The October 31 draft worked through rules in five jurisdictions. Those passages were checked once and not since, so they are not restated here. [RFC-0004](../../rfcs/RFC-0004-compliance-pack-interface.md) defines how a pack records rules and evidence; each real rule needs counsel review first.
- **Exact platform facts.** Ad platform features, dates and limits change every few months. The spec describes capabilities as each adapter must declare them, not as any platform offers them today.

## Not reached

- The laptop copy of the Brain's NeoMarketing folder, which holds the November 26 quality-check reports and an 11-stage loop graphic. They were never copied to Drive, so this sweep could not read them.
- Rob's second Claude account.

## Still to come

Robot(Dot) is collecting the ChatGPT and Codex conversations into the Brain and will post links as a reply to agent log entry 20261227-DUET-001. Those sources will be added here as S17 onward when they arrive. Separately, Codex is expanding the Brain archive with Claude conversations and artifacts (agent log DOT-004, 2026-12-27), which may make some private sources here easier to trace.
