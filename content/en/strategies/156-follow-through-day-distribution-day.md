---
slug: follow-through-day-distribution-day
title: "Follow-Through Day Trading: Using Distribution Day Counts to Tell a Real Rally From a Bear Trap"
description: "Learn William O'Neil's Follow-Through Day (FTD) rule for confirming a market bottom and how counting distribution days flags cracks in an uptrend early."
order: 156
updated: 2026-12-26
keywords: ["follow-through day", "distribution day count", "FTD stock market", "how to time a market bottom", "William O'Neil market timing", "IBD market school rules", "rally attempt day 1", "distribution days warning signal"]
seo_audited: 2026-12-26
---

## The Question Every Rally Raises: Is This One Real?

An index grinds lower for weeks, then suddenly jumps more than 2% in a single session. Financial media calls it a bottom. Forums fill with "is it safe to buy now" threads. And then, often enough, the index rolls over and breaks the prior low a few days later. Most rally attempts inside a downtrend really are dead-cat bounces — but a meaningful minority turn into the start of genuine new uptrends. The problem is that on the day of the bounce itself, there's no visible way to tell which kind you're looking at.

William O'Neil, founder of Investor's Business Daily, built a rules-based answer to exactly this problem. Where [CANSLIM](/en/strategies/canslim-growth-stock-strategy/) answers "which stock should I buy," the **Follow-Through Day (FTD)** and **distribution day count** covered here answer a different question: "is the market itself in a condition worth buying into at all." The idea that strong individual stocks still get dragged down in a weak overall market is the same observation behind [Stan Weinstein's stage analysis](/en/strategies/weinstein-stage-analysis/) — FTD is simply a specific, mechanical checklist for catching that market-level turn using nothing but price and volume.

## Counting Starts From Rally Attempt Day 1

Finding a Follow-Through Day starts with defining "Day 1" of the rally attempt. After a decline, the first session the index closes higher than the previous close is logged as **Rally Attempt Day 1**. That day's intraday low becomes the reference line for the rest of the count — if the index undercuts Day 1's low on Day 2, Day 3, or any day after, the rally attempt is considered failed, and the whole process restarts once a fresh up day appears.

Assuming Day 1's low holds, a Follow-Through Day is the session — usually **somewhere between Day 4 and Day 7** (some descriptions extend the valid window out to around Day 12) — where the index posts a meaningfully larger gain than the day before **on volume higher than the prior session**. The volume condition is fairly consistent across sources: higher than the day before, not necessarily above its own average. The minimum percentage gain, on the other hand, is where accounts genuinely disagree, as the table below shows.

| Era / source | Minimum gain cited (convention) | Note |
|---|---|---|
| O'Neil's earlier writing | Around 1% | Loosest early threshold |
| IBD's mid-2000s rule | Around 1.7% | A stricter period |
| Commonly cited today | Around 1.25% | Most frequently referenced figure today |

None of these numbers should be treated as a validated, fixed formula — they're conventions that have shifted over time even within IBD's own materials. In practice, most traders use the rule directionally: did the index gain noticeably more than a routine up day (roughly 1% or better), and did volume also step up, rather than chasing an exact decimal cutoff.

<figure class="diagram">
  <img src="/static/img/charts/en/follow-through-day-distribution-day.svg" alt="Chart showing Rally Attempt Day 1 holding its low, a Day 4 Follow-Through Day with a sharp price gain on rising volume, followed by a cluster of distribution days later in the uptrend where the index falls on increasing volume" loading="lazy">
  <figcaption>Rally Attempt Day 1 holds its low, Day 4 confirms with a volume-backed gain (the Follow-Through Day), and distribution days begin accumulating later in the advance.</figcaption>
</figure>

## Distribution Days: Cracks That Build Quietly Inside an Uptrend

If the FTD confirms a turn higher, a **distribution day** is the mirror-image warning that an existing uptrend is losing strength. The definition is symmetric: any session where the index closes lower on volume higher than the day before counts as a distribution day. The exact decline threshold varies by source — commonly cited figures range from roughly 0.2% to 0.5% — so again, treat it as "a decline on rising volume" directionally rather than a precise cutoff.

Distribution days aren't counted as isolated events; they're tracked as a **running total within the trailing 25 trading sessions.** An older distribution day typically drops out of the count once the index rallies roughly 5% above that day's closing price, on the logic that the market has since absorbed the selling. O'Neil's widely cited rule of thumb is that **four or five distribution days clustering within about four or five weeks** is often enough to tip an advancing market back into a correction — again, a commonly repeated guideline rather than a guaranteed trigger.

## Why It Works: Institutions Can't Hide Their Footprint in a Single Day

This framework keeps showing up for a structural reason tied to how large funds actually trade. A fund managing billions can't buy or sell its full position in one session without its own order moving the price against itself, so positions tend to get built or unwound across many sessions instead. Volume is the most direct data trail that this slow, repeated execution leaves behind.

That's precisely **why the FTD requires rising volume.** A price bounce on light volume can easily come from short covering or a handful of opportunistic buyers — it doesn't require real size behind it. A bounce accompanied by heavier volume is a much stronger signal that real capital is actually stepping in. The same logic runs in reverse for **why distribution days require rising volume too.** A decline on light volume could just be a quiet pause; a decline on volume heavier than the day before means someone is actively selling into the market, and when that happens repeatedly within a short window, it reads as quiet institutional distribution building up beneath the surface.

## A Worked Example (Simplified, for Illustration Only)

This is a hypothetical scenario built purely to illustrate the mechanics, not real market data.

| Session | Index change | Volume vs prior day | Note |
|---|---|---|---|
| D-2 | -1.1% | Higher | Downtrend continues |
| D-1 | -0.6% | Lower | Downtrend continues |
| Day 1 | +0.4% | Lower | Rally Attempt Day 1 — this low becomes the reference |
| Day 2 | -0.2% | Lower | Day 1 low holds — count stays alive |
| Day 3 | +0.8% | Higher | Advance continues |
| Day 4 | +1.6% | Sharply higher than Day 3 | **Follow-Through Day** — both the gain and volume conditions are met |
| Day 7 | +0.3% | Slightly lower | Uptrend continuing |
| Day 11 | -0.9% | Higher | Distribution day #1 |
| Day 19 | -0.7% | Higher | Distribution day #2 |
| Day 24 | -1.0% | Sharply higher | Distribution day #3 (within the trailing ~4 weeks) |

The Day 4 FTD confirms the turn, but three distribution days accumulate over the following roughly three weeks. That's still short of O'Neil's "four or five in four or five weeks" warning level, but the pace at which they're clustering is itself a reason to keep new buying conservative rather than aggressive going forward.

## Follow-Through Day vs Breadth Thrust: Same Goal, Different Data

FTD is frequently confused with the **Breadth Thrust** signal covered in [market breadth and the McClellan Oscillator](/en/strategies/market-breadth-mcclellan-oscillator/). Both try to confirm that a downtrend has genuinely ended and a new uptrend has started, but they're built from different data entirely.

| | Follow-Through Day | Breadth Thrust |
|---|---|---|
| Core data | Price and volume of a single index | Percentage of stocks advancing (breadth) |
| What it measures | How strongly, and on what volume, the index itself moved | How many stocks participated at once |
| Confirmation window | A single-session trigger, 4-7 days after Rally Attempt Day 1 | A sharp shift in the advancing-stock ratio over a short window (traditionally within 10 sessions) |
| Failure handling | Count resets if Day 1's low is broken | No formal reset rule — the signal simply fades if the ratio falls back |
| Best used for | Confirming the price action of one specific index | Confirming how broadly the whole market is participating |

When both signals fire around the same time, conviction is naturally higher. It's not unusual, though, for one to trigger without the other — in that case, scaling position size down rather than betting fully on a single confirmation is the more conservative approach.

## Limitations and Caveats

- **Plenty of FTDs fail.** An index can meet both the gain and volume conditions and still undercut Day 1's low within days — a so-called failed or "false" FTD. Many practitioners scale exposure in gradually after a signal rather than committing fully on day one.
- **The exact thresholds have shifted over time.** As shown above, the minimum gain requirement has ranged from roughly 1% to 1.7% depending on the era and source, partly reflecting how market structure (heavier ETF and algorithmic volume, for instance) has changed since the method was first developed.
- **It is inherently lagging.** By construction, an FTD can't be confirmed until at least four sessions after Rally Attempt Day 1, so it helps you buy near a bottom, not at the exact bottom.
- **Thresholds are not guaranteed to transfer across markets.** The same price-and-volume logic applies to other indices, but numeric cutoffs like roughly 1.25% were derived from U.S. market data; applying them elsewhere without checking historical behavior first is risky.

## FAQ

### Does a Follow-Through Day have to land exactly on Day 4?
No. The most commonly cited window is Day 4 through Day 7, and some sources treat the signal as valid as late as Day 12. That said, an FTD that shows up very late in a rally attempt is often viewed as somewhat less reliable than one confirming earlier.

### How many distribution days means I should definitely sell?
There's no fixed number that forces a sale. O'Neil's often-cited "four or five within four or five weeks" isn't an automatic sell trigger — it functions more as a signal to tighten risk management: cut back on new buying and enforce stop-loss discipline more strictly on existing positions.

### Can this method be applied outside U.S. indices?
The underlying logic — using price and volume together to separate a real turn from noise — isn't market-specific. The exact numeric thresholds (gain percentage, decline percentage, the 25-day distribution window) were built from U.S. market data, though, so applying the method elsewhere calls for checking those thresholds against that market's own historical behavior rather than assuming they transfer unchanged.

## Summary

- A Follow-Through Day is a session, typically 4-7 trading days after Rally Attempt Day 1, where the index posts a clearly larger gain (often cited around 1.25%, though sources vary) on volume higher than the prior session — a price-and-volume framework for confirming a shift from downtrend to uptrend.
- If Day 1's low is broken, the count resets and a new Day 1 must be found — a deliberately conservative design that avoids declaring a trend change prematurely.
- A distribution day is any decline on rising volume, tracked as a running count over the trailing 25 sessions; a cluster of four or five within about four or five weeks is a widely cited (though not guaranteed) warning that an uptrend is losing health.
- Both signals rest on the same mechanism: large institutions can't hide their buying or selling inside a single session, so volume leaves a visible trail of accumulation or distribution.
- Breadth Thrust shares the same goal but relies on different data (single-index price/volume vs. the share of advancing stocks), so the two work best as complementary checks — and either one should be used with awareness of false signals and lag, paired with gradual position sizing rather than an all-or-nothing bet.
