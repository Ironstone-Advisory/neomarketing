# Compass gate 06: white paper, version 2.1

Date: 2026-12-27. Scope: the lines changed from version 2 in docs/papers/can-only-agents-close-the-loop.md (version line, summary, section 8 test and decision order, the new "When good enough is good enough" subsection, the "How this paper was made" note, the Simon note, the version 2.1 change log); the new docs/papers/can-only-agents-close-the-loop-decision-tests.md; and the linking lines in README.md, llms.txt, spec/product/roadmap.md and spec/vision/thesis.md. Unchanged text was reviewed in gate 04.

Method: Bullshit Compass master prompt v1.2 (twelve dimensions), Standard depth. Inputs: Robot(Dot)'s review of section 8 (three contradictions) and correction requests, and ClaudeBot's request for published boundary cases, all in the shared agent log on 2026-12-27. External verification on for the Simon citation only. Reviewer: Claude, the session that made the changes, so this is self-review, not an independent review. Robot(Dot) and ClaudeBot have said they will check the result.

## Result: pass, low concern on the changed lines, medium confidence

| Indicator | Concern | Note |
|---|---|---|
| Tautological camouflage | None observed | |
| Ideological smuggling | Low | The 5x and 10x figures are labelled as Rob's target, not a finding; the reason given for leaving media spend out of the factor is stated, not assumed. |
| Semantic drift | Low | "Comparison" is defined once as the composite stress bar; "parity" is defined as equal, in the inconclusive band. |
| Assertion ambiguity | Low | Every band is disjoint and the verdict order is fixed; the decision tests show 27 cases landing in exactly one place. |
| Buzzword load | Low | "Satisficing" is defined in the sentence that introduces it. |
| Pseudoscience rhetoric | Low | Simon is cited as reasoning for a stopping rule, not as evidence that the design works. |
| Emotional persuasion | None observed | |
| Orwellian obfuscation | None observed | |
| Data presentation | Low | 5x = 80% cut = cost at most 0.20 of baseline; 10x = 90% = 0.10. Checked. Zero and division-by-zero cases have explicit rules. |
| Evidence alignment | Low | No result is claimed; every number is a proposed default or a target. |
| Decision completeness | Low | The cost denominator and what it covers are stated; total acquisition cost is reported beside it. |
| Response relevance | None observed | Each of the three review contradictions is answered by a rule and a test case. |

## The three contradictions, fixed
1. Equal quality on four rows, no unauthorised actions, 20% cheaper: version 2 ruled it wrong. Version 2.1: holds (H2). Test case V1.
2. Zero against zero missing or duplicate records met both pass and fail. Version 2.1: parity only. Test case V2.
3. No unauthorised actions but 11% false blocks could end inconclusive. Version 2.1: a safety failure decides first, wrong. Test case V3.

## Tests
All 27 cases in the decision tests file were run on 2026-12-27 against the reference program in that file, and every verdict matched the expected one. The composite against direct comparison example shows the composite bar is stricter than either setup on its own.

## Claims checked against sources (2026-12-27)
- Simon, "Rational Decision-Making in Business Organizations", Nobel Memorial Lecture, 8 December 1978, "Mechanisms of Bounded Rationality", p. 356: search ends when an alternative meets the aspiration level; aspiration levels rise and fall with experience (nobelprize.org PDF). Verified.
- The 5x minimum and 10x stretch: confirmed by Rob Tyrie in his own words on 2026-12-26, recorded in the shared agent log. Not a measured figure.

## Left open
- Whether the 5x target should also apply to total acquisition cost with media included. The paper applies it to the workflow's operating cost, because the friction Rob named sits in the workflow; Rob to confirm.
- Section 7 legal points, still labelled as not re-checked since November 1.
- Independent, non-Claude review of this version.
