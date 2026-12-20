---
slug: td-sequential-demark
title: "TD Sequential Indicator: Reading Setup 9 and Countdown 13 Exhaustion Signals"
description: "How Tom DeMark's TD Sequential counts Setup (1-9) and Countdown (1-13) bars to flag trend exhaustion, plus TDST lines and risk-level stops."
order: 150
updated: 2026-12-20
keywords: ["TD sequential indicator", "TD9 setup meaning", "Tom DeMark indicator", "TD sequential 9 13 countdown", "TDST line trading", "how to read TD sequential", "TD combo vs TD sequential", "demark sequential bitcoin"]
seo_audited: 2026-12-20
---

## What TD Sequential Actually Counts

TD Sequential is a counting indicator built by the veteran Wall Street analyst Tom DeMark. Unlike a moving average or an oscillator, it doesn't compute a price level or a momentum value — it simply compares each close to the close a fixed number of bars earlier and keeps a running tally. You'll still see it referenced constantly in live market commentary: crypto and macro analysts routinely flag a "perfected TD9" or a "monthly TD9 buy signal" on Bitcoin or major index charts, and it's exactly that kind of real-time reference that keeps the indicator in active use decades after DeMark introduced it. A widely discussed example was the first "perfected" monthly TD9 buy setup on Bitcoin since mid-2022 — analysts flagged it explicitly as a timing signal worth watching, not a guaranteed bottom call.

The underlying logic is straightforward. No trend lasts forever, and if a trend is genuinely still in force, price should keep closing further away from where it was a few bars back. In a downtrend, if sellers are truly still dominant, today's close should keep coming in below the close from four bars earlier, bar after bar. DeMark's observation was that once that condition holds for nine consecutive bars, the odds that selling pressure is running out of fuel rise noticeably. In other words, TD Sequential isn't measuring how far price has moved — it's measuring how long and how consistently a move has kept its rhythm going in one direction. That makes it conceptually similar to an RSI or stochastic divergence (both try to catch exhaustion), but mechanically it's a completely different, purely counting-based tool.

## TD Setup (1-9): The First Exhaustion Signal

TD Setup is phase one: a count of nine consecutive bars.

- **Buy Setup**: completes when the close is **lower** than the close four bars earlier for nine bars in a row. It signals that selling pressure inside a downtrend has kept the same rhythm for nine straight bars — commonly called a "TD9" — which is read as rising odds of a bounce, not a guarantee of one.
- **Sell Setup**: the mirror image — nine consecutive closes **higher** than the close four bars earlier, signaling that buying momentum inside an uptrend may be running thin.

The rule to remember is that this count of nine must be **strictly consecutive**. If the condition breaks at any point — say, on bar 7 of a developing buy setup the close comes in above the close four bars back — the count resets to zero and starts over from scratch. That strict consecutiveness is the single biggest structural difference from Countdown, covered next.

Most traders also check a **perfection** filter before trusting a completed setup. For a buy setup, bar 8 or bar 9's low needs to be at or below the lows of bars 6 and 7; for a sell setup, bar 8 or 9's high needs to be at or above the highs of bars 6 and 7. A setup that completes without meeting this condition is "unperfected," and many traders treat it as a noticeably weaker signal.

Once a setup completes, its high and low get used to draw a **TDST line**. For a buy setup, the setup range's highest high becomes TDST resistance; for a sell setup, the lowest low becomes TDST support. A closing break back across that line is the key invalidation trigger for the Countdown phase described below.

## TD Countdown (1-13): A Stricter Second Confirmation

Few traders act on a completed setup by itself. Most wait for the **Countdown** phase that follows it — a stricter, second-stage count that runs to 13.

- **Buy Countdown**: after a buy setup completes, count every bar whose close is **at or below the low two bars earlier**. Once 13 of those qualifying bars have accumulated, Countdown is complete.
- **Sell Countdown**: the mirror condition — closes at or above the high two bars earlier, accumulated to 13.
- **The "true 13" qualifier**: a condition cited across most sources is that bar 13 of a buy countdown needs its low to come in at or below the close of countdown bar 8 for the signal to count as a "true" or "qualified" 13; the sell-side mirror compares bar 13's high to bar 8's close. The exact wording of this rule varies slightly by book and by charting platform, so it's best treated as a commonly cited convention rather than one universally fixed definition.

The biggest structural difference from Setup is that the 13 qualifying bars in Countdown **don't need to be consecutive**. Non-qualifying bars can sit in between without breaking the count — it just keeps accumulating whenever a qualifying bar shows up. The invalidation rule is also different: Countdown isn't cancelled by a single non-qualifying bar, but it is cancelled if price closes back across the TDST line, since that's read as the original trend reasserting itself. Setup resets on any broken bar; Countdown cancels only on a TDST break.

## Setup vs. Countdown, Side by Side

Both phases belong to the same indicator, but they count differently and serve different roles — worth laying out directly.

| | TD Setup (1-9) | TD Countdown (1-13) |
|---|---|---|
| Purpose | First-stage exhaustion signal | Second-stage confirmation of the setup |
| Comparison | Close vs. close 4 bars earlier | Close vs. low (or high) 2 bars earlier |
| Can it start anytime? | Yes | Only after a setup completes |
| Consecutiveness | Must be 9 bars in a row; any break resets | No consecutiveness required; qualifying bars just accumulate |
| Invalidation | Resets immediately on a broken bar | Cancelled by a closing break back across TDST |
| Typical reliability | Weaker signal, rarely a standalone trigger | Often treated as the stronger confirmation signal |
| Common shorthand | "TD9" | "TD13" |

<figure class="diagram">
  <img src="/static/img/charts/en/td-sequential-demark.svg" alt="TD Sequential buy setup and countdown structure: nine consecutive closes each lower than the close four bars earlier count up from 1 to 9 to complete a buy setup (TD9), the setup range's high becomes the TDST resistance line, and a subsequent buy countdown accumulates qualifying bars (close at or below the low two bars earlier) up to 13, with a risk-level stop marked below the lowest low of the structure" loading="lazy">
  <figcaption>Once a buy setup (1-9) completes, its range high becomes the TDST resistance line, and a buy countdown (1-13) begins, accumulating only the bars that satisfy its own condition. A risk-level stop sits just below the lowest low of the combined structure.</figcaption>
</figure>

## TDST Lines and Setting a Risk-Level Stop

TD Sequential doesn't hand you a clean, formula-driven price target the way a measured-move pattern does. Instead, it defines risk through a **risk level** — a stop placed just beyond the "true low" or "true high" of the setup or countdown range that produced the signal.

- **Stop for a buy signal** (completed Setup 9 or Countdown 13): just below the lowest low recorded across that setup/countdown range.
- **Stop for a sell signal**: just above the highest high recorded across that range.

The TDST line serves a different purpose from the stop — it's the line that determines whether the signal is still considered live at all. If price closes back above TDST resistance while a buy countdown is still developing, the renewed selling pressure is read as reasserting the original downtrend, and the whole signal sequence is typically treated as cancelled. As covered in Lesson 6's [Risk/Reward and Money Management](/en/strategies/risk-reward-money-management/), the real discipline with TD Sequential — same as with any signal-based system — is deciding in advance exactly where you'd admit the read was wrong, not just where the signal fired.

## A Worked Example

Say a hypothetical stock starts declining from $52.00. Here's how the daily comparison against the close four bars earlier builds a buy setup:

| Bar | Close | Close 4 bars earlier | Condition met? | Running count |
|---|---|---|---|---|
| 1 | $52.00 | $53.80 | Lower | 1 |
| 2 | $51.20 | $53.10 | Lower | 2 |
| 3 | $50.60 | $52.40 | Lower | 3 |
| 4 | $49.90 | $52.00 | Lower | 4 |
| 5 | $49.30 | $51.20 | Lower | 5 |
| 6 | $48.70 | $50.60 | Lower | 6 |
| 7 | $48.10 | $49.90 | Lower | 7 |
| 8 | $47.60 | $49.30 | Lower | 8 |
| 9 | $47.00 | $48.70 | Lower | 9 (Setup complete) |

Bar 9 completes a buy setup (TD9). If bar 8's low ($47.40) and bar 9's low ($46.90) both sit below the lows of bars 6 and 7, this qualifies as a perfected setup. The setup range's high was $53.80, which becomes the TDST resistance line.

From here, instead of bouncing immediately, price keeps drifting slightly lower. Every bar whose close sits at or below the low from two bars earlier gets added to the running count; bars that don't qualify are simply skipped without resetting anything. Once 13 qualifying bars have accumulated — without price ever closing back above the $53.80 TDST line along the way — the buy countdown completes.

- **Entry reference point**: the bar where Countdown 13 completes
- **Stop (risk level)**: just below the lowest low recorded across the entire setup-plus-countdown range (say, $44.80)
- **What would invalidate it**: a close back above the $53.80 TDST resistance line at any point during the countdown

## How TD Combo Differs

TD Combo is a stricter variant of the same framework, designed to cut down on false signals compared to the standard Countdown. It uses the same basic comparison — close versus the low or high two bars earlier — but adds extra conditions, such as requiring each qualifying bar's close to sit below the prior qualifying bar's close (for the buy side), which makes it fire noticeably less often than standard Countdown. In practice, traders often watch both side by side: a standard Countdown completing while Combo hasn't yet is treated as a weaker, earlier-stage version of the same read.

## Combining It with Other Exhaustion Signals

TD Sequential aims at the same target as RSI divergence or reversal candlestick patterns — spotting exhaustion — but gets there through a completely different calculation, which makes it a useful cross-check rather than a replacement. If the RSI oversold zone covered in Lesson 10's [Four Mean Reversion Approaches](/en/strategies/mean-reversion-four-ways/) lines up with a completed TD9, or a reversal candle pattern from Lesson 52 shows up right around Countdown 13, that confluence is generally read as far more convincing than either signal firing alone. On the other hand, if a TD9 completes while RSI stays neutral and the broader trend indicator is still firmly pointed the same direction, many traders treat that as a reason to wait for further confirmation rather than acting on the count by itself.

## FAQ

### What exactly does "TD9 just printed" mean?
It means a buy (or sell) setup's nine-bar count completed consecutively on that bar — the current down (or up) move has held the same rhythm for nine straight bars. It signals that exhaustion odds have risen, not that a reversal is confirmed to happen immediately; trends not infrequently keep running for a while even after a TD9 prints.

### Should I enter a trade as soon as TD9 appears?
Generally not recommended on its own. Most traders treat a completed setup as an early warning rather than a trigger, and wait for Countdown to complete, or for confirmation from another signal (a reversal candle, a divergence), before considering an entry. Acting purely on Setup risks trading against a trend that hasn't actually finished exhausting itself yet.

### What's the real difference between TD Combo and standard Countdown?
Both run a 13-bar second-stage count, but Combo adds stricter bar-to-bar conditions — for instance, requiring each qualifying close to be lower than the prior qualifying close on the buy side — which makes it fire less often. Think of it as the more conservative sibling of standard Countdown.

### Does every charting platform show the same TD Sequential numbers?
Not always. The finer details — especially the "true 13" qualifier and exactly which bar anchors the TDST line — are implemented slightly differently across books and platforms, so the same chart can show a count that's off by one or two bars depending on the source. Picking one platform and sticking with it consistently cuts down on this confusion.

## Limitations and Caveats

- **Not a confirmed-reversal signal**: both TD9 and TD13 flag rising odds of exhaustion, not a guaranteed turn. In a strong trend, setups can print repeatedly while price keeps moving the same direction regardless.
- **No validated win-rate statistics**: there's no broad, publicly validated track record for TD Sequential's success rate. Specific success stories shared on social media or in trading communities shouldn't be generalized into an implied probability.
- **Platform-to-platform rule differences**: as the FAQ notes, the "true 13" qualifier and the exact TDST anchor bar differ slightly across implementations, which can shift the count by a bar or two on the same chart.
- **Best used as a cross-check, not standalone**: confluence with other exhaustion signals — divergence, reversal candles, market structure — is generally viewed as adding reliability; acting on the count alone is not commonly recommended.
- **The risk level isn't a fixed formula**: stop placement at the true high/low of the structure is a widely used convention, not a universal rule, and should be adjusted for the underlying's own volatility.

## Summary

- TD Sequential counts how long a move keeps the same rhythm by comparing today's close to the close four bars earlier (Setup) or the low/high two bars earlier (Countdown) — it measures price levels nowhere in the process.
- TD Setup (1-9) must complete as nine strictly consecutive bars, resets on any break, and completion (TD9) draws a TDST line from the setup range's high or low.
- TD Countdown (1-13) only starts after Setup completes, doesn't require consecutive bars, but is cancelled by a closing break back across the TDST line — a stricter second confirmation stage.
- TD Combo is a more conservative variant of Countdown with added bar-to-bar conditions, and stops are placed using the "risk level" convention — just beyond the true high/low of the structure that produced the signal.
- Neither TD9 nor TD13 guarantees a reversal, and no validated win-rate statistic exists for the indicator, so cross-checking against other signals and defining a clear stop in advance matters more than reacting to the count alone.
