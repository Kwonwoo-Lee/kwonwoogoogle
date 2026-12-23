---
slug: andrews-pitchfork
title: "Andrews' Pitchfork Trading: Drawing Trend Channels From 3 Points and the Median Line Pullback"
description: "Learn how Andrews' Pitchfork projects a trend channel from three swing points, how to trade the median line pullback, and how it differs from parallel channels and Fibonacci."
order: 153
updated: 2026-12-23
keywords: ["andrews pitchfork", "andrews pitchfork trading strategy", "median line trading", "how to draw pitchfork", "pitchfork vs parallel channel", "trend channel trading", "schiff pitchfork", "pitchfork indicator"]
seo_audited: 2026-12-23
---

## What Andrews' Pitchfork Actually Draws

Andrews' Pitchfork is a trend-channel drawing tool developed in the 1960s–70s by economist Dr. Alan Andrews, and it earns its name from the shape it produces: three parallel lines fanning out across a chart like the tines of a pitchfork. The center line, called the **median line**, acts as the handle, with an upper and a lower line running parallel to it at equal distance on either side. It remains one of the more consistently used drawing tools on platforms like TradingView, showing up repeatedly in trend-channel educational content.

What sets it apart from most other trendline and channel tools is that it **projects support and resistance into price action that hasn't happened yet**. A parallel channel or a Fibonacci retracement works within a span defined by two points you've already seen play out. The pitchfork instead uses a third point to extend its lines rightward, into space price hasn't reached. The underlying idea is that if price has been moving at a given slope and within a given width, there's a reasonable chance it continues doing so going forward — it's a way of visualizing trend momentum, not a prediction of where price must go.

## How to Draw It: Picking Three Swing Points

Drawing a pitchfork means picking three consecutive, meaningfully significant swing highs or lows. For an uptrend, the typical sequence looks like this.

| Pivot | Role | What to look for |
|---|---|---|
| P1 (anchor point) | The reference point the whole trend channel is built from | A clear reversal point right before the trend begins |
| P2 | The first swing in the opposite direction after P1 | A pullback low (or high) clearly distinct from P1 |
| P3 | The second swing in the opposite direction after P2 | A swing in the same direction as P2, formed as the trend continued |

Once the three points are set, the tool calculates the midpoint between P2 and P3, then draws a line from P1 through that midpoint — this becomes the **median line**. It then adds a line through P2 running parallel to the median (the lower tine) and a line through P3 running parallel to the median (the upper tine), completing the fork shape. The fact that all three lines stay strictly parallel to each other is the single most important geometric property of the tool.

<figure class="diagram">
  <img src="/static/img/charts/en/andrews-pitchfork.svg" alt="Andrews' Pitchfork structure: three swing points (P1, P2, P3) forming the median line and the parallel upper and lower tines, with a buy entry at the lower tine and sequential targets at the median line and upper tine" loading="lazy">
  <figcaption>A pitchfork built from P1 and the P2-P3 midpoint for the median line, with parallel upper and lower tines running through P3 and P2. A retest of the lower tine sets up a long entry, with the median line and upper tine used as sequential price targets.</figcaption>
</figure>

## The Median Line: A Gauge of Buying and Selling Pressure

Andrews considered the median line, not the outer tines, the most important line on the whole chart. In his original explanation, price approaching the median line and failing to reach it is read as a sign that one side — buyers or sellers — is relatively stronger at that moment. Conversely, price slicing cleanly through the median line is read as the trend gaining strength, not losing it.

In practice, the median line gets used in three distinct ways:

- **Support/resistance level**: in an uptrend, the median line frequently acts as support on pullbacks, and a bounce off it is commonly treated as a trend-continuation entry signal.
- **First profit target**: for a trade entered off the lower tine, the median line is usually the first level price is expected to reach on a retracement.
- **A gauge of trend strength**: the more times price approaches the median line and fails to reach it, the more that's read as a warning that opposing pressure is building.

## Trading the Pitchfork: Buy the Lower Tine, Sell the Upper Tine

The most common way to trade a pitchfork resembles ordinary channel trading. Working from a pitchfork drawn on an uptrend, the sequence looks like this:

1. **Entry**: once price pulls back to the lower tine and shows a reversal candle there (a long lower wick, a bullish engulfing bar), that's treated as a long entry opportunity. Waiting for a retest-and-bounce, rather than entering the instant price merely touches the line, is the more conservative version of this approach.
2. **First target**: take partial profit around the median line.
3. **Second target**: if price pushes cleanly through the median line and the trend keeps going, hold the remainder toward the upper tine.
4. **Stop-loss**: placed below the lower tine, or below the most recent swing low. A break below the channel is read as evidence that the slope the channel was built on is no longer valid.

For a downtrend, every piece of this logic flips: enter short at the upper tine, and target the median line and then the lower tine.

**Worked example**: say a stock forms P1 (a low) at $48.00, P2 (a high) at $56.00, and P3 (a low) at $52.00. The lower tine of the resulting upward-sloping pitchfork sits at roughly $50.50 in the current price range. If price pulls back to that zone and prints a long lower-wick reversal candle, that's the long entry. If the median line sits around $55.00 at that point in time and the upper tine around $59.50, entering at $50.50 with a stop just below the prior low at $49.80 puts the risk at $0.70, against a reward of $4.50 to the median line — a risk/reward ratio of roughly 1:6.4. This illustrates the tool's basic trade-off: the wider the channel, the more favorable the theoretical risk/reward looks, but the longer you typically have to wait for price to actually reach the lower tine, so these setups don't come around often.

## Andrews' Pitchfork vs. Parallel Channel vs. Fibonacci Retracement

All three tools share the premise that price tends to move within a bounded range, but they differ in how many points they need and how they handle the space price hasn't reached yet.

| | Andrews' Pitchfork | Parallel Channel | Fibonacci Retracement |
|---|---|---|---|
| Points required | 3 (P1, P2, P3) | 2+ (a trendline plus a parallel line) | 2 (a high and a low) |
| Center reference line | Yes — the median line is the core reference | None — only upper and lower bounds | None |
| Projection into unseen price | Extends the angle and spacing forward | Extends parallel to the trendline | Only measures ratios inside a completed move |
| Primary use | Reading the overall push-and-pull of a trend channel | Simple channel-boundary trading | Finding pullback entry zones |
| Subjectivity | High — results shift a lot with pivot choice | Moderate — depends on trendline slope chosen | Low — ratios are fixed once the high/low are picked |

In practice, traders tend to use these tools together rather than exclusively — checking, for example, whether the 61.8% Fibonacci retracement level overlaps with the pitchfork's median line. The retracement-ratio concepts covered in Lesson 30's [Fibonacci Retracement and Extension](/en/strategies/fibonacci-retracement-extension/) apply directly here.

## Variants: Schiff Pitchfork and Modified Schiff

One known weakness of the original pitchfork is that if P1 happens to be an unusually sharp, spike-like reversal point, the median line's slope can end up too steep to track actual price behavior well. The **Schiff Pitchfork** was developed to fix this: instead of starting from P1 itself, it starts the median line from the midpoint between P1 and P2. This tends to produce a gentler slope that tracks longer-term trends more reliably. The **Modified Schiff Pitchfork** goes a step further, using a different reference point rather than simply the P1–P2 midpoint — the exact construction differs slightly between charting platforms, so it's worth checking the specific documentation of whichever platform you're using before relying on it.

## FAQ

### How do I know which three points to pick for a pitchfork?
There's no fixed formula — it comes down to subjectively identifying points where the trend's direction visibly shifted. Because two traders can reasonably pick different three-point sets on the same chart, a common piece of practical advice is to favor swings that stand out clearly on a longer timeframe and avoid small, ambiguous pivots that only show up on a very short one.

### Does breaking the median line mean the trend is reversing?
No. A median line break is generally read as a sign the trend is strengthening, not reversing — in an uptrend, a clean push through the median line is more often interpreted as acceleration. An actual trend reversal needs separate confirmation, such as price breaking outside the channel entirely or a market-structure shift like the break of structure / change of character covered in Lesson 48.

### Does Andrews' Pitchfork have a validated win rate?
No officially verified statistics or backtested results exist for it. Because picking the three points is inherently subjective, two traders can draw meaningfully different channels on the same stock over the same period. It's best treated as a supporting tool for gauging a trend's rough width and momentum, always paired with an independent stop-loss rule and confirmation from other signals.

## Limitations and Caveats

- **Subjectivity**: because pivot selection varies by trader, the same chart can produce pitchforks with noticeably different slopes. It's better approached as a tool for framing the broad shape of a trend than as a mechanical signal generator.
- **Breaks down in regime shifts**: if market character changes after the three points are set — a volatility spike, a macro surprise — a channel built on the old slope stops being meaningful. The fix is simply to redraw the pitchfork from fresh swing points.
- **Not meant to be traded in isolation**: mechanically buying or selling every touch of the median line or a tine, without checking candlestick behavior, volume, or another indicator, is generally discouraged. The same principle from Lesson 9's [Trend Pullback Re-Entry Strategy](/en/strategies/trend-pullback-ma/) — that being right about the trend doesn't mean every point in it is a valid entry — applies directly here.
- **Don't mix timeframes carelessly**: a pitchfork drawn on monthly or weekly bars has a completely different width and slope than one drawn on daily or hourly bars. Decide which timeframe you're working on before interpreting any signal from it, or the channel's logic breaks down.

## Summary

- Andrews' Pitchfork uses three swing points (P1, P2, P3) to draw a median line plus parallel upper and lower tines, projecting a trend channel forward into price action that hasn't happened yet, not just describing the range already seen.
- The median line is the single most important reference: whether price stalls before reaching it or slices through it cleanly says something about the relative strength of buyers versus sellers.
- The standard trading approach buys at the lower tine and sells at the upper tine, with the median line used as a first target and the opposite tine as a second.
- It resembles a parallel channel or Fibonacci retracement, but is distinguished by needing a third point to project forward and by having a dedicated center reference line that those tools lack.
- Because pivot selection is subjective and no validated win rate exists, use it alongside candlestick signals, volume, and market-structure context, and always define an independent stop-loss rule before trading off it.
