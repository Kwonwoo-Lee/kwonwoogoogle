---
slug: pre-fomc-drift
title: "Pre-FOMC Drift: Why the S&P 500 Tends to Rise Before Fed Announcements"
description: "The pre-FOMC announcement drift shows the S&P 500 rising in the 24 hours before Fed decisions. Learn the NY Fed research, how to trade it, and its limits."
order: 129
updated: 2026-11-29
keywords: ["pre-FOMC drift", "pre-FOMC announcement drift strategy", "trading FOMC with SPY", "FOMC trading strategy", "Fed meeting stock drift", "how to trade Fed announcements", "FOMC day trading strategy", "Lucca Moench FOMC"]
seo_audited: 2026-11-29
---

## Prices Move Before the News Even Breaks

Lesson 69, [How to Trade FOMC and CPI Releases](/en/strategies/fomc-cpi-news-trading/), covers what happens in the violent few seconds right after a scheduled release. But there's a separate, well-documented pattern that shows up earlier — in the roughly 24 hours *before* the Fed's rate decision even lands. Researchers call it the **pre-FOMC announcement drift**: a tendency for the S&P 500 to rise, on average, in the day leading into a scheduled FOMC meeting, before a single word of the statement has been read.

That sounds backwards at first. Nothing has been announced yet, so why would the market move in anticipation of it? This lesson walks through the New York Fed research that first documented the pattern, the leading explanation for why it happens, how traders actually structure the trade, and — just as important — why you shouldn't treat it as a sure thing.

## The Numbers Behind It: Lucca & Moench

The most widely cited source on this pattern is a 2015 *Journal of Finance* paper by David Lucca and Emanuel Moench of the New York Fed. Using data from 1994 through 2011, they backtested a simple hypothetical strategy: **hold the S&P 500 only during the 24 hours before each scheduled FOMC statement**, and hold cash the rest of the time.

| Holding period | Average annualized excess return (over the risk-free rate) |
|---|---|
| Only the 24 hours before FOMC announcements | About 3.89% |
| All other days combined | About 0.89% |

In other words, a hypothetical strategy that was invested only during the handful of days surrounding the Fed's eight scheduled meetings a year outperformed a strategy invested during the other roughly 357 days of the year by a wide margin. The authors went further, estimating that a large share of the S&P 500's total realized excess return since 1994 is concentrated in this narrow pre-announcement window. They also found no clear evidence of the same pattern before 1980 — suggesting it's tied to the modern era of scheduled, pre-announced Fed meetings rather than something timeless.

One caveat up front: these are results from a specific historical sample (1994–2011), not a verified fact about markets today. As covered further down, later research suggests the size of this effect has varied over time, and there's no guarantee it repeats at the same magnitude going forward.

## Why This Happens: Getting Paid to Carry Uncertainty

The most commonly cited explanation is that investors demand **compensation for holding event risk** through the uncertain window before a major policy decision. The logic runs like this:

- An FOMC decision is one of the single biggest inputs into the discount rate used to price nearly every financial asset. Going into the announcement, holders of risk assets are carrying real uncertainty about which way that rate path is about to move.
- Investors who'd rather not carry that uncertainty try to reduce exposure ahead of the event, and whoever is willing to absorb that risk on the other side of the trade is thought to require a return for doing so. That required return is one proposed source of the pre-announcement drift.
- Some analysts also point to options dealers rebalancing delta and gamma hedges ahead of a known volatility event, which can add a mild, mechanical upward tilt to spot prices — a dynamic in the same family as the dealer-hedging flow covered in [Gamma Exposure (GEX)](/en/strategies/gamma-exposure-gex/).

It's worth being direct here: Lucca and Moench themselves describe the pattern as a "puzzle" in their own paper. Follow-up research has found that the direction of the rate decision (hike vs. cut) and whether policy is tightening or easing don't explain the size of the drift. There's no single, fully agreed-upon explanation for why the effect concentrates specifically in the pre-announcement window — several competing hypotheses remain on the table.

## How to Actually Trade It

The mechanics traders use to apply this pattern are fairly simple.

1. **Entry**: Buy an index-linked position near the prior day's close, or at the open on the day of the FOMC statement.
2. **Holding period**: Hold through to just before the statement drops — typically 2:00 PM ET — and exit around that time. Some traders extend the hold through Chair Powell's press conference roughly 30 minutes later, but the original research measured the window only up to the statement itself.
3. **Instruments**: S&P 500-tracking ETFs like SPY, IVV, or VOO, E-mini S&P 500 (ES) futures, or long calls on the index are the common choices. ETFs and futures make the directional bet simple; calls cap downside at the premium paid, though the cost scales with implied volatility going into the meeting.
4. **Frequency**: The FOMC holds eight scheduled meetings a year, so this is a **low-frequency strategy** — roughly eight trading windows annually, each lasting about a day.

## Pre-FOMC Drift vs. Trading the Release Itself

Both strategies trade the same event, but the source of the edge and the execution risk are almost opposite.

| | Pre-FOMC drift | Trading the release (Lesson 69) |
|---|---|---|
| Timing | Positioned roughly 24 hours *before* the statement | The violent seconds to minutes *right after* the statement |
| Source of edge | A statistical drift attributed to compensation for carrying event-risk uncertainty | Repricing as the actual number clashes with the priced-in consensus |
| Directional bias | Historically skewed long (long-only index bias) | No inherent direction — breakout or fade can both apply |
| Execution conditions | Normal spreads and liquidity, same as any other day | Spreads widen sharply; slippage risk is high |
| Trade frequency | 8 times a year, roughly one day held per trade | Multiple times a month if CPI and payrolls are included |
| Main risk | Average per-trade edge is small relative to trading costs | Misjudging the direction of the initial spike and getting caught in a sharp reversal |

The two aren't mutually exclusive. Some traders chain them together: ride the pre-FOMC drift into the close before the statement, flatten the position right before the release, and then switch into one of the release-moment strategies from Lesson 69 for the volatile window that follows.

## A Worked Hypothetical Example

The numbers below are a simplified hypothetical meant to illustrate the math, not a verified record of any real trade.

Suppose SPY is trading at $450, and a trader buys 100 shares ($45,000 notional) at the prior day's close, then sells at $452.50 right before the FOMC statement the next day. That's a $250 gain, or about 0.56% on the position. Repeating a similar gain across all eight FOMC meetings in a year would compound to roughly 4.5% annually on a simple basis — in the same ballpark as the 3.89% annualized excess return Lucca and Moench measured, though not identical. The flip side matters just as much: a single meeting where an unexpected overnight headline or data surprise drives a 2–3% drop before the statement can erase several good trades' worth of gains. Because the average expected gain per trade is small to begin with, bid-ask spread and commissions can eat into the edge faster than they would on a strategy with a larger per-trade target.

<figure class="diagram">
  <img src="/static/img/charts/en/pre-fomc-drift.svg" alt="Diagram showing the S&P 500 drifting gradually higher during the 24-hour window from the prior day's close to just before the FOMC statement, contrasted with a sharp, volatile price swing at the moment the statement is released" loading="lazy">
  <figcaption>The gradual, upward-sloping "drift window" in the 24 hours before the statement has a different return source and execution environment than the sharp volatility spike at the moment of release itself.</figcaption>
</figure>

## Limits and the Current Debate

Pre-FOMC drift is a well-documented academic pattern, but there are real reasons not to treat it as a guaranteed edge.

- **The effect's size varies over time.** Follow-up studies report that the drift isn't uniform across every period — some find it weakens significantly following sharp spikes in the VIX. That connects back to the volatility regimes covered in [VIX Term Structure](/en/strategies/vix-term-structure-contango-backwardation/).
- **A possible publication effect.** Like many documented academic anomalies, some practitioners argue that once the 2015 paper made the pattern widely known, increased arbitrage activity may have eroded part of the original edge. This is a commonly raised concern, not a settled fact.
- **The full FOMC cycle is more complicated than a single 24-hour window.** Later research (including work by Cieslak and co-authors) argues that returns follow a broader cyclical pattern across the weeks following FOMC meetings, not just the day before — meaning a simple 24-hour window doesn't capture the whole picture.
- **Per-trade expected gain is small.** As the worked example shows, the average expected return per trade is often well under 1%, so trading costs, slippage, and taxes can meaningfully erode the real-world edge.
- **Macro tail risk doesn't disappear.** Being positioned in the 24 hours before a meeting doesn't shield you from unrelated geopolitical headlines or surprise data releases that can move the market sharply in either direction before the Fed even speaks.

## FAQ

### Does the pre-FOMC drift show up every single meeting?

No. It's a statistical tendency observed on average across many meetings, not a rule that holds every time — plenty of individual pre-FOMC windows have moved lower instead. The published results also come from one specific historical sample period, with no guarantee the same magnitude repeats going forward.

### Can this be combined with the release-moment strategies from Lesson 69?

Yes, structurally they cover different time windows, so chaining them is possible: hold through the pre-FOMC drift window, flatten before the statement, then switch to a straddle breakout or fade approach for the release itself. Just keep in mind that trading both windows back-to-back also doubles your transaction count and costs.

### Does this pattern apply outside US index products?

The FOMC is a US monetary policy event, so US index products like SPY, ES futures, and Nasdaq-100 trackers are the most direct way to express it. Some research has found comparable pre-announcement patterns in other major international equity indices, though the strength of the effect appears to differ by market, and traders outside the US should validate it against their own instrument before relying on it.

## Summary

- The pre-FOMC announcement drift describes a tendency for the S&P 500 to rise, on average, in the 24 hours before a scheduled FOMC statement — most widely documented in a 2015 study by the NY Fed's Lucca and Moench covering 1994–2011.
- Their research found an average annualized excess return near 3.89% for holding only that 24-hour window, versus about 0.89% for all other days — and no clear pattern before 1980; this is a historical result, not a promise of future repetition.
- The leading explanation is compensation for carrying event-risk uncertainty into an announcement, though the original researchers themselves call the pattern an unresolved "puzzle."
- It differs fundamentally from the release-moment strategies in Lesson 69 in terms of edge source, execution conditions, and risk — and the two can be chained together across the same FOMC cycle.
- Treat it cautiously: the effect reportedly weakens after VIX spikes, may have eroded since becoming widely known, and produces a small per-trade edge that's sensitive to trading costs.
