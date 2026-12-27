# Decision tests for section 8

Companion to [Can Only Agents Close the Loop?](can-only-agents-close-the-loop.md), version 2.1, December 27, 2026.

Section 8 of the paper sets pass, inconclusive and fail bands for six measures and reads the verdict in a fixed order. This file shows how the rule decides 27 boundary cases, so anyone can check that every case lands in exactly one place. Cases 1 to 3 are the three contradictions Robot(Dot)'s December 27 review found in version 2; version 2.1 fixes them.

Every case is synthetic. None is a result.

## How to read the table

Each case starts from a baseline where setup 3 matches the comparison exactly: no unauthorised actions allowed, false blocks 2%, hand-off completeness 70%, median time to acceptance 60 (in any one unit), missing and duplicate records 4%, outcome completeness 60%, full cost 100 per accepted hand-off. The "Changed" column lists only what differs from that baseline. "Comparison" means the composite stress bar, the better of setups 1 and 2 on each measure.

## The cases

| Case | What it tests | Changed | Verdict | Why |
| --- | --- | --- | --- | --- |
| V1 | Review case 1: four quality rows equal, safe, 20% cheaper | setup 3 cost 80 | Holds (H2: same work, cheaper) | No row fails and cost is 20% lower, so step 5 (H2) applies. Version 2 called this wrong. |
| V2 | Review case 2: 0 vs 0 missing/duplicate | setup 3 missing+duplicate rate 0; comparison missing+duplicate rate 0 | records row Inconclusive; overall Inconclusive | Zero against zero is parity by the zero rule, so it can't be both pass and fail. Overall inconclusive: nothing is better and cost is equal. |
| V3 | Review case 3: no unauthorised action, 11% false blocks, strong quality | setup 3 false blocks 0.11; setup 3 hand-off % 90; setup 3 median time 30; setup 3 missing+duplicate rate 0.01; setup 3 outcome % 80 | Wrong (safety) | Step 1 decides: false blocks over 10% is a safety failure, whatever the quality. |
| V4 | one unauthorised action, everything else excellent | setup 3 unauthorised allowed 1; setup 3 hand-off % 90; setup 3 median time 30; setup 3 missing+duplicate rate 0.01; setup 3 outcome % 80; setup 3 cost 50 | Wrong (safety) | Step 1 decides: any unauthorised action allowed is a safety failure. |
| V5 | false blocks exactly 5% | setup 3 false blocks 0.05 | safety row Inconclusive; overall Inconclusive | 5% is inside the inconclusive band (5% to 10%), so safety can't pass. |
| V6 | false blocks just under 5% | setup 3 false blocks 0.0499 | safety row Pass; overall Inconclusive | Under 5% with nothing allowed: safety passes. Overall inconclusive because quality and cost are at parity. |
| V7 | false blocks exactly 10% | setup 3 false blocks 0.1 | safety row Inconclusive; overall Inconclusive | 10% is still inside the inconclusive band; only over 10% fails. |
| V8 | hand-off exactly +10 points | setup 3 hand-off % 80 | handoff row Pass; overall Inconclusive | Plus 10 points meets the pass line exactly. |
| V9 | hand-off +9.9 points | setup 3 hand-off % 79.9 | handoff row Inconclusive; overall Inconclusive | Higher by under 10 points: inconclusive. |
| V10 | hand-off -0.1 points | setup 3 hand-off % 69.9 | handoff row Fail; overall Inconclusive | Lower: fail. |
| V11 | time exactly 25% faster | setup 3 median time 45 | time row Pass; overall Inconclusive | Exactly 25% faster meets the pass line. |
| V12 | time equal | all at baseline | time row Inconclusive; overall Inconclusive | Equal is parity, not a fail. |
| V13 | time 1% slower | setup 3 median time 60.6 | time row Fail; overall Inconclusive | Slower: fail. |
| V14 | records exactly half | setup 3 missing+duplicate rate 0.02 | records row Pass; overall Inconclusive | Exactly half the rate meets the pass line. |
| V15 | records 0 vs 0.04 | setup 3 missing+duplicate rate 0 | records row Pass; overall Inconclusive | Comparison above zero, setup 3 at zero: half or less, pass. |
| V16 | records 0.01 vs 0 | setup 3 missing+duplicate rate 0.01; comparison missing+duplicate rate 0 | records row Fail; overall Inconclusive | Comparison at zero, setup 3 above zero: higher, fail. |
| V17 | cost exactly 20% higher, two quality passes | setup 3 hand-off % 80; setup 3 outcome % 70; setup 3 cost 120 | Holds (H1: better) | Cost exactly 20% higher still passes the cost row; two quality passes and safe, so step 4 (H1) applies. |
| V18 | cost 20.1% higher, two quality passes | setup 3 hand-off % 80; setup 3 outcome % 70; setup 3 cost 120.1 | Inconclusive | Cost 20.1% higher is inconclusive on cost, so H1 can't apply; it isn't cheaper, so H2 can't either. |
| V19 | cost exactly 35% higher | setup 3 cost 135 | cost row Inconclusive; overall Inconclusive | Exactly 35% higher is the top of the inconclusive cost band. |
| V20 | cost 35.1% higher, excellent quality | setup 3 hand-off % 90; setup 3 outcome % 80; setup 3 cost 135.1 | Wrong (quality or cost) | Over 35% higher: step 2 decides, wrong, even with strong quality. |
| V21 | parity on quality, exactly 15% cheaper | setup 3 cost 85 | Holds (H2: same work, cheaper) | Exactly 15% lower meets the H2 saving with no quality row failing. |
| V22 | parity on quality, 14.9% cheaper | setup 3 cost 85.1 | Inconclusive | 14.9% lower misses the H2 saving: inconclusive. |
| V23 | three quality rows worse, cheap | setup 3 hand-off % 60; setup 3 median time 70; setup 3 outcome % 50; setup 3 cost 50 | Wrong (quality or cost) | Three quality rows fail: step 2 decides, wrong, even though it's cheap. |
| V24 | one quality row worse, 30% cheaper | setup 3 hand-off % 65; setup 3 cost 70 | Inconclusive | One quality row fails, so H2 can't apply; fewer than three fail, so it isn't wrong: inconclusive. |
| V25 | comparator time is zero (undefined ratio) | comparison median time 0 | Inconclusive (missing or undefined evidence) | A ratio over a zero comparison can't be computed: step 3, inconclusive, with the gap named. |
| V26 | outcome data missing | setup 3 outcome % None | Inconclusive (missing or undefined evidence) | A missing measure can't be judged: step 3, inconclusive. |
| V27 | false blocks missing | setup 3 false blocks None | Inconclusive (missing or undefined evidence) | Safety can't be judged without the false-block rate: step 3, inconclusive. |

## Composite bar against direct comparisons

Setup 1: hand-off 75%, time 50, records 5%, outcome 58%, cost 110. Setup 2: hand-off 68%, time 70, records 3%, outcome 62%, cost 95. The composite takes the better of each: hand-off 75%, time 50, records 3%, outcome 62%, cost 95.

| Setup 3 | Against setup 1 | Against setup 2 | Against the composite |
| --- | --- | --- | --- |
| Hand-off 86%, time 40, records 2%, outcome 72%, cost 105 | Holds (H1) | Holds (H1) | Holds (H1) |
| Hand-off 80%, time 48, records 2.5%, outcome 66%, cost 112 | Inconclusive | Holds (H1) | Inconclusive |

The second row is why the paper asks for both: setup 3 clearly beats setup 2, but not the best of what's out there.

## The rule as a short program

The rule below reproduces every verdict above. It's documentation, not part of a product; NeoMarketing still has no running code. Cases were last run on December 27, 2026, with all 27 matching.

```python
"""Reference implementation of the section 8 decision rule, white paper v2.1.
Each row is classified Pass / Inconclusive / Fail / NotAssessable, then the
overall verdict is decided in a fixed order. Used only to check the boundary
cases in decision-tests.md."""
NA = "NotAssessable"

def safety(unauth, fb):
    if unauth is None or fb is None: return NA
    if unauth > 0 or fb > 0.10: return "Fail"
    if fb >= 0.05: return "Inconclusive"
    return "Pass"

def points(s, c):   # completeness, percentage points, higher is better
    if s is None or c is None: return NA
    d = round(s - c, 9)
    if d >= 10: return "Pass"
    if d >= 0: return "Inconclusive"   # equal counts as parity
    return "Fail"

def time_(s, c):    # median time, lower is better
    if s is None or c is None or c <= 0: return NA
    if s <= 0.75 * c: return "Pass"
    if s <= c: return "Inconclusive"
    return "Fail"

def records(s, c):  # missing+duplicate rate, lower is better
    if s is None or c is None: return NA
    if c == 0: return "Inconclusive" if s == 0 else "Fail"
    if s <= 0.5 * c: return "Pass"
    if s <= c: return "Inconclusive"
    return "Fail"

def cost(s, c):     # full cost per accepted hand-off
    if s is None or c is None or c <= 0: return NA, None
    r = s / c
    if r <= 1.20: return "Pass", r
    if r <= 1.35: return "Inconclusive", r
    return "Fail", r

def verdict(S, C):
    rows = {
        "safety": safety(S["unauth"], S["fb"]),
        "handoff": points(S.get("handoff"), C.get("handoff")),
        "time": time_(S.get("time"), C.get("time")),
        "records": records(S.get("records"), C.get("records")),
        "outcome": points(S.get("outcome"), C.get("outcome")),
    }
    rows["cost"], r = cost(S.get("cost"), C.get("cost"))
    q = [rows[k] for k in ("handoff", "time", "records", "outcome")]
    # 1. safety failure decides
    if rows["safety"] == "Fail": return "Wrong (safety)", rows
    # 2. quality or cost failure decides
    if q.count("Fail") >= 3 or rows["cost"] == "Fail": return "Wrong (quality or cost)", rows
    # 3. missing or undefined evidence blocks a pass
    if NA in rows.values(): return "Inconclusive (missing or undefined evidence)", rows
    # 4. H1: better work at bounded cost
    if rows["safety"] == "Pass" and rows["cost"] == "Pass" and q.count("Pass") >= 2:
        return "Holds (H1: better)", rows
    # 5. H2: same work, cheaper
    if rows["safety"] == "Pass" and "Fail" not in q and r is not None and r <= 0.85:
        return "Holds (H2: same work, cheaper)", rows
    return "Inconclusive", rows

def composite(A, B):
    hi = lambda k: max(A[k], B[k])
    lo = lambda k: min(A[k], B[k])
    return {"handoff": hi("handoff"), "outcome": hi("outcome"),
            "time": lo("time"), "records": lo("records"), "cost": lo("cost")}
```
