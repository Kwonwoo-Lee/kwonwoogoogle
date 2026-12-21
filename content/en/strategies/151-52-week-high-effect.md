---
slug: 52-week-high-effect
title: "The 52-Week High Effect: Why Nearness to a High Predicts Returns Better Than Momentum"
description: "Learn the 52-week high effect — George & Hwang's finding that proximity to a 52-week high beats past returns as a predictor — and how to screen for it."
order: 151
updated: 2026-12-21
keywords: ["52 week high effect", "52 week high trading strategy", "52 week high breakout strategy", "anchoring bias stock trading", "momentum investing factor", "how to trade stocks near 52 week high", "52 week high stock screener", "george hwang 52 week high"]
seo_audited: 2026-12-21
---

## A Stock Hitting a New High Isn't the Same Signal as Being Near One

Most traders' gut reaction to a 52-week high is caution — "it's already run too far." Academic research on this exact question points the other way: stocks sitting close to their 52-week high, almost regardless of how strong their recent price run has been, have historically tended to keep outperforming afterward. This is known as the **52-week high effect**.

The finding was formalized by Thomas George and Chuan-Yang Hwang in a 2004 paper published in the *Journal of Finance*. Using U.S. equity data, they showed that a stock's **nearness ratio** — how close its current price sits to its 52-week high — predicted future returns better than its trailing 6- or 12-month return did. In other words, "how close is price to its high right now" carried more signal than "how much has it gone up lately."

That sounds a lot like the [general momentum trading covered in Lesson 2](/en/strategies/momentum-trading/), but the trigger is different in an important way. Ordinary momentum trading rides any stock with a strong recent price and volume trend, regardless of why. The 52-week high effect measures exactly one thing: distance from a single fixed reference point — the trailing 52-week high. A stock with a fairly unremarkable six-month return can still qualify if it happens to be sitting right at its high, while a stock with a flashier recent run can be excluded if it has already pulled well back from its peak. That distinction is the whole point of this lesson.

## Why It Works: Anchoring Bias and the Resistance Paradox

The leading behavioral explanation for the effect is **anchoring bias** — the tendency to fixate on an arbitrary reference point when judging whether something is "cheap" or "expensive." For stocks, the 52-week high functions as an unusually strong anchor.

- **An instinctive "too expensive" reaction.** Even when a new high is backed by genuine fundamental improvement, many investors feel psychological resistance simply because the stock is trading at its most expensive level of the past year, and either hesitate to buy or take partial profits. That hesitation has nothing to do with the company's actual value — it's anchored purely to a past price level.
- **Underreaction to good news.** When the catalyst behind a new high is a real earnings beat or a shift in business conditions, investors don't instantly reprice the stock to its new fair value. They stay anchored to the old price level and adjust gradually. This mechanism closely parallels the underreaction story behind [PEAD in Lesson 36](/en/strategies/pead-earnings-drift/) — the difference is that PEAD anchors to a specific earnings-announcement catalyst, while the 52-week high effect anchors to a price level itself.
- **Supply exhaustion at the moment resistance finally breaks.** While "too expensive to buy" sentiment builds up near the high, an actual breakout through it is itself evidence that a meaningful share of the sellers who wanted out at that level have already sold. Once that overhead supply thins out, the drag on price weakens, and the delayed reaction to the original good news can keep playing out as continued upside.

A subtler point worth noting: this same anchoring can cut the other way for less-informed participants. Some research on insider behavior finds that retail investors who misread the 52-week high as a hard resistance level sell into it reflexively — creating selling pressure that, ironically, can hand a better entry to more informed buyers, including company insiders. The honest takeaway is that the 52-week high effect isn't simply "new highs are bullish." It's the net result of a psychological tug-of-war between different groups of investors reacting to the same price level in opposite ways.

## Calculating and Screening the Nearness Ratio

To use this systematically, you first need a number that captures "how close is this stock to its high right now." George and Hwang's nearness ratio is defined as:

**Nearness Ratio (NR) = Current Price ÷ Trailing 52-Week High**

A ratio close to 1.0 means the current price is sitting right at the 52-week high; a ratio like 0.7 means the stock has pulled back meaningfully from its peak. Academic studies typically sort the full universe of stocks into deciles by this ratio and compare the forward returns of the top decile (closest to the high) against the bottom decile (farthest from it) to measure the effect.

**A worked example:**

| Item | Value |
|---|---|
| Stock F's current price | $48.50 |
| Stock F's trailing 52-week high | $50.00 |
| Stock F's nearness ratio | 48.50 ÷ 50.00 = **0.97** |
| Stock G's current price (same day) | $32.00 |
| Stock G's trailing 52-week high | $50.00 |
| Stock G's nearness ratio | 32.00 ÷ 50.00 = **0.64** |

Both stocks share the same $50 historical high, but the nearness ratio tells two very different stories. F is sitting right under its ceiling; G has fallen 36% off its peak. Even if F and G had posted similar six-month returns, the 52-week high effect would predict that F — the stock closer to its high — is more likely to outperform going forward. In practice, a nearness ratio of roughly 0.90–0.95 or higher is a common way to flag a first-pass candidate list, though that specific cutoff is a convention used by different researchers and screening tools, not a fixed rule.

<figure class="diagram">
  <img src="/static/img/charts/en/52-week-high-effect.svg" alt="Diagram showing a stock price absorbing selling pressure near its 52-week high due to anchoring bias before breaking out and continuing higher, alongside a bar chart showing that stocks in higher nearness-ratio deciles have historically shown stronger forward returns" loading="lazy">
  <figcaption>Left: price absorbs anchoring-driven selling near the 52-week high (dashed line) before breaking out and continuing higher. Right: the general academic pattern — higher nearness-ratio deciles (closer to the 52-week high) have historically shown stronger forward returns, though exact magnitudes vary by study and period.</figcaption>
</figure>

## Building a Practical Screen

Trading on the nearness ratio alone is crude and risky. A workable screen typically layers on several additional conditions.

| Filter | Common convention | Why it matters |
|---|---|---|
| Nearness ratio (NR) | 0.90–0.95 or higher | Keeps only stocks genuinely close to their 52-week high |
| Confirmed close, not intraday | New high confirmed on a closing basis | Filters out a brief intraday touch that doesn't reflect sustained strength |
| Volume | Clearly above the recent average | Confirms the breakout is driven by real buying, not thin trading |
| Broader market/sector trend | Index itself in an uptrend | As with [Lesson 20's Weinstein stage analysis](/en/strategies/weinstein-stage-analysis/), signals from individual stocks carry less weight when the index is in a downtrend |
| Distance from the all-time high | Bonus if the 52-week high is also close to the stock's all-time high | Later research finds the effect concentrates when the 52-week high approaches the stock's full historical high |

That last condition deserves a closer look. A 2022 follow-up study found that both the 52-week high effect and ordinary price momentum generate statistically meaningful profits mainly when a stock's 52-week high is close to its all-time high — and that the effect largely disappears when the 52-week high sits far below the stock's historical peak (a stock that was once far more expensive, but has only set a new high within the past year). That's a reminder that not every "52-week high" carries the same signal quality.

## 52-Week High Effect vs. Momentum Trading vs. the Darvas Box

All three strategies deal with stocks near new highs, which makes them easy to mix up. The real distinction is in what each one actually measures and how it's executed.

| Aspect | 52-Week High Effect | General Momentum Trading (Lesson 2) | Darvas Box (Lesson 74) |
|---|---|---|---|
| Core metric | Nearness ratio (price ÷ 52-week high) | Strength and persistence of a recent price/volume trend | A breakout above the ceiling of a box formed after a new high |
| What drives it | Distance from one fixed reference point, independent of past return magnitude | The trend itself, regardless of cause | Supply absorption within a sideways box |
| How it's executed | Decile-ranking, factor-style screening; closer to a longer holding approach | Held as long as the trend stays intact, no fixed horizon | Scaled entries on each box breakout, with the stop trailed up box by box |
| Academic basis | Underreaction driven by anchoring bias (George & Hwang, 2004) | Continuation of existing trends, with several competing behavioral explanations | Grew out of one trader's personal record-keeping into a breakout-trading template |
| Built-in stop rule | None — risk management must be layered on separately | Exit on trend or indicator breakdown | Below the floor of the box that triggered entry |

The key takeaway from this comparison: the 52-week high effect was never designed as an entry/exit timing tool. It's closer to an academic **factor** — something traders use to narrow down a watchlist of names worth a closer look, then combine with a concrete timing tool like breakout trading or the Darvas box to decide exactly when to get in and where to get out.

## A Worked Trade Walkthrough

Consider Stock H, a mid-cap semiconductor equipment maker that has traded between $28 and $44 over the past year and has spent the last three weeks consolidating around $42. Its 52-week high is $44, giving it a nearness ratio of 42 ÷ 44 = 0.955 — already clearing the "near the high" threshold above. Checking further, that $44 level is also close to the stock's entire trading history since its listing, satisfying the "near the all-time high" bonus condition as well.

If the stock then closes at $44.50 on volume 2.5 times its recent average, setting a confirmed closing-basis new high, three conditions line up at once: nearness ratio, volume confirmation, and a genuine close-based breakout. A rules-based trader might scale into a position near the next session's open, sizing it according to the framework in [Lesson 6 on risk/reward and position sizing](/en/strategies/risk-reward-money-management/), with a stop placed near $44 — the old high that should now act as support. A move back below that level would suggest the breakout has failed rather than merely paused. This is a hypothetical example built to illustrate the mechanics, not a claim about any specific win rate or expected return.

## Limitations and Pitfalls

- **Many investors read the high as resistance, not as strength.** Some research specifically documents less-informed investors treating the 52-week high as a hard ceiling and selling into it reflexively. A trader targeting this effect needs to account for that temporary, misreading-driven selling pressure, and the time it can take to absorb.
- **False breakouts are common.** Price often tags the high briefly on thin intraday volume and fails to hold. Screening on the nearness ratio alone, without a closing-basis confirmation, raises the odds of chasing a fake breakout.
- **The effect's strength appears to depend on overall market sentiment.** Some studies find this strategy delivers strong excess returns during broadly optimistic market regimes but can actually underperform during pessimistic ones — meaning the edge isn't independent of the market's overall mood.
- **Whether it's a true anomaly is still debated.** Some research argues the effect can't be explained by standard risk factors (beta, size, value) and is a genuinely behavioral mispricing; not every academic agrees with that framing, and the debate hasn't fully settled.
- **This is a statistical tendency across many stocks and periods, not a guarantee on any single trade.** Decile-ranking studies report averages across hundreds or thousands of names. A nearness ratio that looks clean on one stock doesn't prevent that specific position from losing money — define your stop before you enter, not after.

## FAQ

### Isn't a 52-week high just resistance? Why would that be a buy signal?
Both things are true at once. The high genuinely acts as psychological resistance for a lot of investors — but the fact that price actually breaks through it is itself evidence that a meaningful chunk of the sellers at that level have already been absorbed. The 52-week high effect accepts both ideas together: resistance exists, and a confirmed break of it tends to raise the odds of continuation.

### How is this different from ordinary breakout trading?
[Lesson 4's support/resistance breakout](/en/strategies/support-resistance-breakout/) and the Darvas box both focus on the exact moment price clears a specific level — the box ceiling, a resistance line. The 52-week high effect, by contrast, is a factor that simply measures how close current price sits to one fixed benchmark, then ranks and screens candidates by that distance — a slower, more systematic filter rather than a timing trigger. In practice, many traders combine the two: use the 52-week high effect to build a watchlist, then use breakout trading to time the actual entry.

### Does this effect show up outside U.S. stocks?
The original research is built on U.S. equity data, but anchoring bias itself isn't a U.S.-specific psychological quirk, so there's a reasonable case the underlying mechanism generalizes to other markets. That said, differences in liquidity, the share of retail participation, and price-limit rules vary by market, so it's safer to treat the principle — nearness ratio plus volume and trend confirmation — as a starting framework to test locally rather than assuming published U.S. figures transfer unchanged.

## Summary

- The 52-week high effect, formalized by George and Hwang (2004), is the finding that a stock's nearness ratio (price ÷ 52-week high) predicts future returns better than its past return magnitude does.
- The leading explanation is anchoring bias: investors fixate on the 52-week high as a psychological "too expensive" reference point and underreact to genuinely good news, adjusting their valuation gradually rather than all at once.
- A practical screen combines the nearness ratio (commonly 0.90–0.95 or higher) with a closing-basis breakout confirmation, above-average volume, a favorable broader market trend, and ideally a 52-week high that's also close to the stock's all-time high.
- It's a different kind of tool than general momentum trading or the Darvas box — more of an academic factor for building a watchlist than a timing signal — so it's often combined with a concrete breakout technique to decide the actual entry and stop.
- Some investors misread the high as resistance and sell into it, and the effect's strength appears to vary with overall market sentiment, so it's safer to pair the nearness ratio with a predefined stop and other confirming conditions rather than trading on it mechanically alone.
