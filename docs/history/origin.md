# Origin: the loop in Rob's words

On 2026-10-31, in a working session with Claude, Rob Tyrie described a workflow he kept coming back to. This is his text as it opens the October 31 draft paper meant for publication (source S02 in the [source register](source-register.md)), lightly edited there for punctuation and not changed here.

> There's a workflow for insurance I keep coming back to. It connects marketing to sales to remarketing in a loop, focused on ChatGPT campaigns and ads. A campaign editor, builder and generator. A multi-layer funnel. Publish, monitor, optimize. Leads flow down the funnel or get assigned to an agentic bot to prime a sale and hand it to a human sales agent. Drip follow-up. Remarketing. Feed the new campaign.
>
> Under all of it there's a data layer that logs every transaction, an agent to summarize and normalize the data, multiple views of analytics to help operate the system, and an author to plan at the marketing strategy level. Self-balancing, and able to manage complex personalized segmentation.
>
> Start with ChatGPT. Only AI chatbot ads. Make it AI-company independent. I call it NeoAgenticMarketing.

## What he added the same day

These are his decisions from the same session (source S01), paraphrased:

- **Scope stops at the lead.** He wasn't interested in quoting yet. That belongs to sales execution after a salesperson has the lead. Marketing data flows into the lead, especially when a marketing agent qualifies it and enriches it with what was collected and a score.
- **The agency is responsible.** The advertiser holds the compliance duties. AI agents do the work on behalf of responsible humans.
- **The value is the data across the whole loop,** from campaign creation through sales execution. Performance marketing is possible but not the focus.
- **Simple enough for a five-person agency** to use and succeed with.
- **A rich compliance pack** starting from general country patterns, with state and provincial examples: Ontario, Texas, Florida, Illinois and New York, chosen for regulation and population.
- **Publish a public version** to share the idea and get in front of it, keeping private commercial material out.

The name in the repository is NeoMarketing. NeoAgenticMarketing remains the long form.

## What changed since

- **ChatGPT first became mock first.** The December 17 repository inventory proposed, and the first public files on 2026-12-26 adopted, a mock reference adapter followed by stubs for at least two ad platforms, so the design stays independent of any one AI company (see [`adapters/`](../../adapters/README.md)). The intent, AI chatbot ads, is unchanged.
- **"Only agents" became a hypothesis.** The November 1 white paper argued that only agentic systems can run this loop. [Version 2](../papers/can-only-agents-close-the-loop.md), written on 2026-12-26 at Rob's request and merged on 2026-12-27, states it as a claim to test against a capable conventional process.
