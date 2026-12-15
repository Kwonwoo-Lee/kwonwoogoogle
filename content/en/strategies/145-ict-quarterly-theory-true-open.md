---
slug: ict-quarterly-theory-true-open
title: "ICT Quarterly Theory and the True Open: Trading the Fractal AMDX Cycle Across Timeframes"
description: "ICT Quarterly Theory splits yearly, monthly, weekly, and daily price into four AMDX phases, anchored by the True Open."
order: 145
updated: 2026-12-15
keywords: ["ICT quarterly theory", "true open trading strategy", "ICT true open", "AMDX cycle trading", "quarterly theory explained", "ICT fractal time theory", "true day open midnight NY", "quarterly theory true open"]
seo_audited: 2026-12-15
---

## If PO3 Works for One Day, Why Not for One Year?

[Lesson 7](/en/strategies/po3-confirm-dol/) covered the three-phase Accumulation-Manipulation-Distribution (AMD) rhythm — but is there any reason that rhythm has to stay confined to a single session or a single day? Over the past two or three years, a framework that answers exactly that question has spread quickly through ICT (Inner Circle Trader)-adjacent trading education content and the TradingView indicator marketplace under the name **Quarterly Theory**. The core claim is simple: whether you're looking at a year, a day, or a single intraday session, price is said to move through the same four-phase structure. This lesson breaks down exactly how Quarterly Theory slices time, and how its most-cited reference price — the **True Open** — is actually used.

One thing worth being upfront about: Quarterly Theory isn't a framework that ICT himself laid out as a single, settled curriculum. It's closer to a synthesis that a number of secondary educators and indicator developers built on top of ICT's original concepts, extending and reinterpreting them along the way. Because of that, sources don't always agree on the exact anchor dates used for the weekly, monthly, and yearly True Opens. The goal here is to explain precisely why this framework has gained traction and what logic it claims to run on — not to present it as an established, validated rule.

## The Skeleton: Split Any Cycle Into Four, and the Same Rhythm Shows Up

Quarterly Theory starts from a "fractal" premise: whatever cycle you're looking at — a year, a day, a 90-minute session — splitting it into four quarters reveals the same four roles playing out every time. Lesson 7's AMD (Accumulation-Manipulation-Distribution) gets one more phase bolted on, making it **AMDX**.

| Quarter | Role | What it means |
|---|---|---|
| Q1 | Accumulation | Price consolidates in a tight range, hiding direction |
| Q2 | Manipulation | A false break of Q1's range absorbs opposing positions and stop-losses — this is exactly the mechanic covered in [Lesson 110's Judas Swing](/en/strategies/ict-judas-swing/) |
| Q3 | Distribution | The genuine, strong directional move that follows the manipulation phase |
| Q4 | Continuation or Reversal | The Distribution-phase trend either keeps extending, or starts turning as the next higher-level cycle sets up |

The central claim of Quarterly Theory is that these same four roles nest on top of each other — at the yearly, monthly, weekly, daily, 6-hour-session, and even 90-minute-session level, all at once. In other words, "right now" is simultaneously some quarter of this year, some quarter of this month, some quarter of this week, and some quarter of today — several layers of cycle, all stacked and running in parallel.

## The True Open: Not the Calendar Open, but Where Q2 Begins

The concept cited most often inside Quarterly Theory is the **True Open**. The key point is that the True Open is *not* the literal first tick of a given cycle. Q1 is considered the low-confidence accumulation phase where direction is still hidden, so **the "real" reference price for that cycle is set at the moment Q2 opens** instead.

<figure class="diagram">
  <img src="/static/img/charts/en/ict-quarterly-theory-true-open.svg" alt="A 24-hour timeline split into four quarters — 18:00-00:00 (Q1 accumulation), 00:00-06:00 (Q2 manipulation, the True Open point), 06:00-12:00 (Q3 distribution), and 12:00-18:00 (Q4 continuation/reversal) — with a caption noting the same structure repeats at the weekly, monthly, and yearly scale" loading="lazy">
  <figcaption>The daily version of Quarterly Theory: 18:00 to midnight is Q1 (accumulation), and midnight (00:00 New York time) marks both the start of Q2 and the True Open. The same four-phase structure is said to repeat at the weekly, monthly, and yearly level.</figcaption>
</figure>

The most commonly cited anchors look roughly like this (sources differ by a day or two in places, hence "roughly").

| Cycle | Q1 | Q2 = True Open | Notes |
|---|---|---|---|
| Daily | Prior day 18:00-00:00 (NY time) | Midnight (00:00) | The most widely agreed-upon anchor, often called the "True Day Open" |
| Weekly | Sunday-Monday | Tuesday's open | Often described as "Tuesday is the real start of the week" |
| Monthly | Week 1 of the month | 2nd Monday's open | Some educators describe this more loosely as just "the 2nd week" |
| Yearly | January-March | April's monthly open | Sounds like the "April effect," but this is a completely different mechanism from the January effect/window dressing covered in [Lesson 136](/en/strategies/window-dressing-january-effect/) |

The thing worth flagging in this table: the daily True Open (midnight) is where most sources converge, but the weekly, monthly, and yearly anchors show real variation in exactly which weekday or which Monday gets used. Before trusting a specific indicator or educator's True Open line, it's worth checking exactly which convention that source is using.

## Using the True Open in Practice: A Directional Bias Filter

The practical use of the True Open is simpler than it might sound. The basic rule: **if price is trading above a cycle's True Open, lean bullish for that cycle; if below, lean bearish.**

Here's a purely hypothetical walkthrough to make this concrete (the numbers below aren't real market data — they're made up to illustrate the logic).

- Say Tuesday's New York open (the weekly True Open) prints at 4,500.
- Through Wednesday and Thursday, price never reclaims 4,500 and stays confined to a 4,470-4,495 range — this week's Q3 (Wed-Thu) would be read as "below True Open, lean bearish."
- Then on Thursday afternoon, price breaks strongly above 4,500 and runs to 4,520 before Q4 (Friday) begins — that shift would be read as the weekly bias flipping from bearish to bullish right at the Q3-to-Q4 boundary.

The important nuance here is that the True Open is **a filter for deciding which side to look for setups on, not a trade signal by itself.** Being above or below the True Open doesn't trigger an entry on its own — in practice it gets combined with an already-established entry framework, such as [Lesson 7's PO3 checklist](/en/strategies/po3-confirm-dol/) or the killzone timing from [Lesson 54's Silver Bullet strategy](/en/strategies/ict-silver-bullet-strategy/).

## Quarterly Theory vs. Killzones: Same Time-Based Lens, Different Question

Because this course already covers killzones (Lessons 7 and 54), and both killzones and Quarterly Theory are time-based ICT concepts, it's easy to conflate the two. But they're built to answer different questions.

| | Quarterly Theory (True Open) | Killzones |
|---|---|---|
| Question it answers | "Which side — long or short — should I be leaning toward for this cycle?" | "Is right now a window where I should even be looking for an entry?" |
| Time scale | Yearly, monthly, weekly, daily — cycles spanning weeks to months | A specific 1-2 hour window within a day (London open, NY AM, NY PM) |
| Output | A directional bias | A go/no-go on timing |
| Can it stand alone? | Tells you direction, not when to actually click the button | Tells you when, but direction still needs to be judged separately |

Quarterly Theory sets the big picture ("lean bullish today"), and killzones narrow that down to a specific window ("so only look for an entry between 9:30 and 11:00"). Materials that teach Quarterly Theory consistently emphasize layering the higher-cycle directional bias together with the lower-cycle entry timing, rather than relying on either alone.

## SMT at the Quarter Boundary: Sequential SMT (SSMT)

[Lesson 50 on SMT divergence](/en/strategies/smt-divergence/) covered cases where two highly correlated assets like ES and NQ disagree at a high or a low. Inside the Quarterly Theory community, a narrower version of this gets its own name: **Sequential SMT (SSMT)** — a divergence that shows up specifically **between two consecutive 90-minute sub-quarters.**

For example: if ES prints a new low during one 90-minute quarter, but NQ fails to make a matching new low during the very next 90-minute quarter, that's treated as a specific case of the general SMT divergence from Lesson 50 — now anchored to the quarter boundary itself as a way of narrowing down, on a tighter timeframe, whether the manipulation phase is actually ending. Like Quarterly Theory itself, this is community terminology rather than an independently validated indicator.

## Limitations and Caveats

A few things are worth being explicit about before leaning on this framework.

- **The anchor dates themselves aren't standardized.** As the table above shows, the exact weekly, monthly, and yearly True Open conventions (Tuesday vs. Monday, 2nd Monday vs. 2nd week generally) vary from source to source. If you're using a specific indicator, check which convention it's actually drawing from.
- **There's essentially no independent validation research.** Like most ICT-derived concepts, Quarterly Theory doesn't come with published academic or statistically rigorous backing for why institutions would supposedly trade on this rhythm. The "it worked here" examples in YouTube videos and indicator descriptions are mostly seller/creator material, not independently audited statistics.
- **It tells you direction, not an entry trigger.** Trading purely off "price is above/below the True Open" isn't the intended use — it's generally meant to be combined with market structure, liquidity levels, and price action confirmation.
- **Tracking too many nested cycles at once invites analysis paralysis.** Trying to track all six layers — yearly, monthly, weekly, daily, session, and micro-session — simultaneously tends to leave no single signal feeling trustworthy. In practice, picking one or two layers that match your actual trading horizon (say, the daily True Open plus a session killzone) is the more workable approach.

## FAQ

### How is the True Open different from a regular session open?
A regular open is just the price at the literal start of a cycle (midnight Monday, January 1st, and so on). The True Open, under Quarterly Theory, refers specifically to the price at the moment Q1 — the low-confidence accumulation phase — ends and Q2 begins. That's why the daily True Open is midnight: not because midnight is special as "the start of the day" per se, but because the daily cycle's Q2 happens to begin right at midnight under this framework's own quarter boundaries.

### Does every trader use the same True Open convention, like the 2nd Monday of the month?
No. The daily True Open (midnight) is where most sources agree, but weekly, monthly, and yearly conventions vary somewhat between educators and indicator developers. If you're following a specific source, check exactly which calendar anchor it uses before trusting its True Open line.

### Can Quarterly Theory alone tell me when to trade?
No. Quarterly Theory and the True Open function as a bias filter — they tell you which direction to prioritize looking in. The actual entry trigger still needs an established framework, such as the liquidity sweep, displacement, and FVG checks from [Lesson 7's PO3 model](/en/strategies/po3-confirm-dol/) or the killzone timing from [Lesson 54's Silver Bullet strategy](/en/strategies/ict-silver-bullet-strategy/).

## Summary

- Quarterly Theory extends Lesson 7's three-phase Accumulation-Manipulation-Distribution (AMD) rhythm into a four-phase **AMDX** structure (adding Continuation/Reversal), and claims this same structure repeats fractally across yearly, monthly, weekly, daily, and session-level cycles.
- The **True Open** isn't a cycle's literal first price — it's the price at the moment Q1 (accumulation) ends and Q2 (manipulation) begins. The daily True Open, at midnight New York time, is the most widely agreed-upon version.
- The main practical use is reading whether price is above or below a cycle's True Open as a directional bias — but that's a filter, not an entry signal on its own.
- Killzones ask "when should I look for an entry," while Quarterly Theory asks "which direction should I be looking in" — the two are typically layered together rather than used in isolation.
- The exact weekly, monthly, and yearly True Open anchors vary across sources, and there's essentially no independent validation research behind the framework — trading off the True Open alone, without market structure and liquidity confirmation, isn't recommended.
