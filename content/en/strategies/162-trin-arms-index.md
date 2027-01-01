---
slug: trin-arms-index
title: "TRIN (Arms Index) Trading: Reading the Volume-Weighted Breadth Ratio for Market Extremes"
description: "How the TRIN (Arms Index) combines advance-decline breadth with volume to flag overbought and oversold extremes, with a worked example and real pitfalls."
order: 162
updated: 2027-01-01
keywords: ["TRIN indicator", "Arms Index trading strategy", "TRIN Arms Index formula", "short-term trading index", "market breadth volume ratio", "overbought oversold stock market indicator", "TRIN reading below 1", "Richard Arms indicator"]
seo_audited: 2027-01-01
---

## A Breadth Indicator That Also Weighs Its Votes

Lesson 35's [Advance-Decline Line and McClellan Oscillator](/en/strategies/market-breadth-mcclellan-oscillator/) count stocks — how many went up, how many went down — with every name getting one equal vote regardless of size. Lesson 96's [NYSE TICK Index](/en/strategies/nyse-tick-index-scalping/) does the same thing, just on a timescale of seconds instead of days. Both tools share one blind spot: a stock with a single share traded counts exactly the same as a stock with ten million shares traded.

The **Arms Index**, universally known by its ticker **TRIN** (short for TRading INdex), was built by market analyst Richard Arms in 1967 specifically to close that gap. Arms — who also developed Equivolume charting and won the Market Technicians Association's lifetime achievement award for it — wanted a single number that captured not just *how many* stocks were rising versus falling, but *how much money* was actually behind that move. TRIN does this by comparing a ratio of advancing-to-declining issues against a ratio of advancing-to-declining volume, and the gap between those two ratios is where the signal lives.

## The Formula, and Why It's a Ratio of Ratios

TRIN is deliberately simple to calculate by hand:

```
Stock Ratio  = Advancing Issues ÷ Declining Issues
Volume Ratio = Advancing Volume ÷ Declining Volume
TRIN = Stock Ratio ÷ Volume Ratio
```

A reading of exactly **1.0** means the two ratios match — volume is distributed across advancers and decliners in roughly the same proportion as the stock count itself. A reading **below 1.0** means advancing volume is outpacing what the stock count alone would predict — in other words, the average winning stock is trading heavier volume than the average losing stock, which reads as genuine buying conviction rather than a handful of big-volume decliners dragging the tape down. A reading **above 1.0** flips that: declining volume is disproportionately heavy relative to how many names are actually falling, which reads as real selling pressure rather than just broad, light-volume drift.

This is the feature that separates TRIN from the A-D Line and McClellan Oscillator. Those tools can be fooled by a day where 2,000 stocks edge up a few cents on thin volume while 500 stocks get dumped hard on heavy volume — breadth alone would call that day "bullish" by stock count, while TRIN would correctly flag the heavy one-sided volume underneath it.

## A Worked Example

Suppose at 2:00 PM the NYSE tape shows:

| Input | Value |
|---|---|
| Advancing issues | 1,800 |
| Declining issues | 1,200 |
| Advancing volume | 900 million shares |
| Declining volume | 450 million shares |

Stock Ratio = 1,800 ÷ 1,200 = **1.50**
Volume Ratio = 900M ÷ 450M = **2.00**
TRIN = 1.50 ÷ 2.00 = **0.75**

Even though advancers only outnumber decliners by a modest 3-to-2 margin, the volume behind the advancers is proportionally even heavier (2-to-1), so TRIN prints comfortably below 1.0 — a bullish read, where the money flowing into winners looks more convincing than the stock count alone suggests.

## Reading the Levels — Conventions, Not Laws

The exact cutoffs below are the thresholds most commonly cited by technicians, not a statistically validated rulebook. Treat them as a starting frame to calibrate against your own market's recent history, the same caveat that applies to TICK's ±1,000 convention.

| TRIN Reading | Common Interpretation |
|---|---|
| Around 1.0 | Neutral — volume and breadth roughly agree |
| 0.50–1.00 | Healthy bullish tape — volume favors advancers |
| Below 0.50 | Often called "overbought" — can mark short-term euphoria rather than pure strength |
| 1.00–2.00 | Bearish tape — volume favors decliners |
| Above 2.00–3.00 | Often called "oversold" — frequently coincides with capitulation-style washouts |

The below-0.5 and above-2.0 extremes deserve special attention because they behave counter-intuitively at first glance. A very low TRIN sounds purely bullish, but technicians have long noted that an extremely low reading can mark a climactic, euphoric buying spike that precedes a short-term pullback — too much one-sided conviction, too fast. Symmetrically, a very high TRIN often shows up right at selling exhaustion, the moment when the last forced sellers are capitulating, which is frequently closer to a bottom than to more downside. This is the same contrarian logic behind Lesson 87's [Fear & Greed Index](/en/strategies/fear-greed-index-sentiment/): a raw number that simply confirms the trend in the middle of its range, but flags a possible exhaustion point at its extremes.

## Opening TRIN and the 10-Day Smoothed TRIN

Two specific variants come up often enough to name separately. **Opening TRIN** uses only the first few minutes of trade right after the bell — since the open concentrates a disproportionate share of the day's volume into a short window, some day traders use it as an early read on which side (buyers or sellers) is showing up with real size, while treating it as noisy and provisional rather than a full-session signal.

The second, more durable application is a **moving average of daily closing TRIN**, typically over 5 or 10 trading days. A single day's TRIN is noisy and prone to one-off distortions, but a multi-day average smooths that out and has historically been used by position traders to spot capitulation-style market bottoms — a sustained run of high daily TRIN readings, averaged together, that eventually peaks and rolls over as selling pressure finally empties out. This smoothed version is arguably the more respected use of TRIN among longer-horizon technicians, versus the single-day snapshot that day traders watch.

<figure class="diagram">
  <img src="/static/img/charts/en/trin-arms-index.svg" alt="An upper panel showing the S&P 500 plunging to a capitulation low and then reversing, paired with a lower panel showing TRIN spiking above 2.0 at the exact same moment before falling back under 1.0, illustrating a TRIN washout-extreme reversal" loading="lazy">
  <figcaption>As the index capitulates into a final washout low, TRIN spikes above 2.0 — heavy volume concentrated in decliners — then rolls back under 1.0 as price reverses, a classic TRIN oversold-extreme signature.</figcaption>
</figure>

## TRIN vs. NYSE TICK: Two Market-Internals Tools, Two Different Jobs

Both are real-time market-internals readings traders watch on intraday timeframes, and the two get confused often enough to warrant a direct comparison.

| | TRIN (Arms Index) | NYSE TICK |
|---|---|---|
| What it measures | Volume-weighted ratio of advancers to decliners | Raw uptick count minus downtick count |
| Inputs | Issue counts **and** share volume | Trade direction only, no volume weighting |
| Neutral value | 1.0 | 0 |
| Typical update cadence | Recalculated continuously, but most often read at the close or as a multi-day average | Recalculated on essentially every trade |
| What an extreme implies | Volume is disproportionately concentrated in one direction | Coordinated program/basket flow is hitting many names at once |
| Best-known use | Spotting capitulation washouts (5–10 day smoothed) | Fading intraday extremes within a single session |

The practical distinction: TICK tells you how many stocks are ticking which way *right now*, while TRIN tells you whether the *volume* behind that move matches its breadth — a heavy, lopsided TRIN reading and a TICK extreme can both be present on the same capitulation day, but they're answering different questions about that day's flow.

## Limitations and Caveats

- **The thresholds are conventions, not validated statistics.** Different platforms and authors cite slightly different cutoffs for "overbought" and "oversold" TRIN levels; none are backed by a peer-reviewed, universally agreed standard.
- **Low-priced, high-volume stocks distort the volume ratio.** Because the denominator is share count rather than dollar value, a handful of cheap, heavily traded names can swing the Volume Ratio more than their actual market impact would justify.
- **Modern market structure has changed what "volume" represents.** With a much larger share of total volume now running through ETFs, index funds, and passive rebalancing than when Arms built the tool in 1967, some technicians argue TRIN's signal has grown noisier over the decades — a reason to favor the smoothed multi-day version over a single snapshot.
- **It inverts, which confuses first-time readers.** A low number is bullish and a high number is bearish — the opposite of most 0–100 sentiment scales — and that inversion is a common source of misreading the signal.
- **It says nothing about which stock to trade.** Like TICK and the McClellan Oscillator, TRIN is a market-wide gauge, not a stock-picking tool, and works best layered with price structure and a defined risk plan from Lesson 6's [Risk/Reward and Money Management](/en/strategies/risk-reward-money-management/).

## FAQ

### Is a TRIN reading above 1.0 always bearish?

Not mechanically always — it means volume is leaning toward decliners more than the stock count alone implies, which is a bearish-leaning read. But extremely high readings (above roughly 2.0–3.0) are more often associated with capitulation and potential bottoms than with the start of a fresh downtrend, so the extreme zones need to be read with the contrarian lens described above rather than taken at pure face value.

### Can TRIN be calculated for the Nasdaq or for KOSPI?

Yes — the calculation itself (advancing/declining issues and volume) isn't exchange-specific, and a Nasdaq-based TRIN ($TRINQ) is published alongside the NYSE version. The same math can, in principle, be built from any market with real-time advance/decline and volume data, including KOSPI, but the historical threshold conventions (like the 0.5/2.0 extremes) were calibrated to NYSE data and would need independent recalibration rather than being applied as-is to a different market's volume profile.

### How is TRIN different from the put-call ratio?

They measure different markets entirely. Lesson 60's [Put-Call Ratio](/en/strategies/put-call-ratio-sentiment/) reads options positioning — how much hedging or speculative betting is happening in derivatives. TRIN reads the underlying cash equity market's own breadth and volume. They can be used together as independent confirmation, but one is not a substitute for the other.

### Is TRIN still worth watching today?

Most technicians would say it's a secondary, confirming tool rather than a primary signal in 2027's market structure — useful as one more lens on whether a big move is backed by genuine one-sided volume, especially at extremes, but rarely traded on its own, and generally more respected in its smoothed multi-day form than as a single intraday print.

## Summary

- TRIN (the Arms Index) divides the advance-decline ratio of stock counts by the advance-decline ratio of share volume, producing a single number that reads breadth and volume together rather than breadth alone.
- A reading near 1.0 is neutral; below 1.0 leans bullish (volume favors advancers disproportionately); above 1.0 leans bearish (volume favors decliners disproportionately) — and the scale is inverted compared to most sentiment indicators, which trips up new readers.
- Extreme readings (roughly below 0.5 or above 2.0–3.0) are conventionally read as contrarian exhaustion signals — euphoric buying or capitulation selling — rather than simple trend confirmation.
- A 5- or 10-day moving average of daily closing TRIN is the more durable application, historically used to spot capitulation-style market bottoms, versus the noisier single-day or opening-TRIN snapshot.
- It shares its underlying data with the A-D Line, McClellan Oscillator, and TICK but answers a distinct question — whether volume is proportionate to breadth — and works best as a confirming layer alongside price structure, never as a standalone signal.
