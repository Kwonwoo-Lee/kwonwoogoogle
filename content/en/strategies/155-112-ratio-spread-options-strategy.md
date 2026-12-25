---
slug: 112-ratio-spread-options-strategy
title: "The 1-1-2 Options Strategy Explained: Turning a Put Debit Spread Into a Credit With Naked Tail Risk"
description: "How the 1-1-2 options strategy popularized by Tom King uses a ratio of short puts to fund a put debit spread for free, and the uncapped risk it hides."
order: 155
updated: 2026-12-25
keywords: ["1-1-2 options strategy", "Tom King 1-1-2 strategy", "put ratio spread", "ratio spread explained", "SPX 1-1-2 strategy", "options ratio spread risk", "naked put selling risk", "what is the 1-1-2 strategy"]
seo_audited: 2026-12-25
---

## A Debit Spread That Pays You Instead

Lesson 58 on [iron condors and credit spreads](/en/strategies/iron-condor-credit-spread/) covered the bull put spread, where you sell a higher strike and buy a lower one for a net credit. Flip that structure around — buy a put closer to the current price, sell a further out-of-the-money put below it — and you get a **bear put spread**, which normally costs money to open: you need the market to actually fall before the position pays off, and you're paying a debit just to put it on.

The **1-1-2 strategy** takes that debit spread and bolts on one more leg: a second pair of short puts struck even further out of the money, whose premium is large enough to fully offset the debit spread's cost — often turning the whole position into a net credit instead. The name just describes the leg count: one long put, one short put (together making the debit spread), and two short puts further down. It's most associated with **Tom King**, a former CME trading-floor veteran who built it into one of the core positions in his income-trading approach, and it has spread fast through retail options communities trading SPX options over the past few years, often pitched as a spread you get "paid to enter."

## Breaking Down the Four Legs

Say SPX is trading at 6,000. A typical 1-1-2 built around 45 days to expiration (Tom King's original framework usually runs 45–60 DTE) might look like this:

1. **Long 1 put** — buy a put reasonably close to the money, say the 5,700 strike. This is the directional leg betting on a decline.
2. **Short 1 put** — sell a put further below, say the 5,550 strike. Combined with leg 1, this is an ordinary bear put spread, same as Lesson 58 — and since the long put's strike is higher than the short put's, this pair normally costs a net debit.
3. **Short 2 puts (naked)** — sell two more puts at a strike much further out, say 5,200. These two contracts have no matching long put underneath them — they're **naked short puts**.

Because the two naked puts in leg 3 are sold deep out of the money (often around 5 delta), their combined premium frequently exceeds the net cost of the debit spread from legs 1 and 2. That gap is what flips the whole position into a **net credit** — a bearish debit spread you get paid to put on.

<figure class="diagram">
  <img src="/static/img/charts/en/112-ratio-spread-options-strategy.svg" alt="Payoff diagram showing the 1-1-2 strategy's profit peaking in a moderate decline range, then the loss slope doubling in steepness once price falls below the short put 2 strike because two naked puts remain uncovered" loading="lazy">
  <figcaption>Profit peaks when price lands between the short put 1 and short put 2 strikes. Below the short put 2 strike, the two naked puts take over and the loss slope steepens to roughly double the rate of the debit-spread range.</figcaption>
</figure>

## Why It Can Be "Free": Put Skew

This works because of **put skew**, a well-documented feature of index options markets. Out-of-the-money puts on indexes like SPX tend to trade at structurally higher implied volatility than at-the-money options — a pattern widely attributed to persistent demand for crash insurance that built up after the 1987 crash and never fully went away. The practical effect: two puts sold at roughly the same delta price richer, in premium terms, the further out of the money they are.

The 1-1-2 leans directly on that gap. The debit spread's legs sit closer to the money, where skew matters less; the two naked short puts sit much further out, where skew inflates their premium disproportionately relative to how far away — and how low-probability — that strike actually is. Selling two of them doubles up on that skew premium, often enough to offset the near-the-money debit spread entirely. That's a pattern that has held up historically, not a guaranteed mathematical law that holds in every volatility regime.

## A Worked Example

SPX at 6,000, roughly 45 days to expiration:

- **Long 1 put, 5,700 strike**: pay 22.00 points
- **Short 1 put, 5,550 strike**: collect 14.00 points
- **Short 2 puts, 5,200 strike**: collect 5.00 points each, 10.00 points total

The debit spread alone costs 22.00 − 14.00 = **8.00 points net**. Adding the 10.00 points from the two naked puts gives 8.00 − 10.00 = **−2.00**, meaning the whole position opens for a **2.00-point net credit** ($200 at SPX's $100 multiplier).

| SPX at expiration | Outcome | Note |
|---|---|---|
| Above 5,700 | All puts expire worthless; keep the full $200 | Max profit zone |
| 5,550–5,700 | Only the long put is in the money; the debit spread's profit is building | Profit grows as price falls |
| At 5,550 | Debit spread captures its full 150-point width; the two naked puts are still out of the money | **Roughly the point of maximum profit**, around 150 + 2.00 ≈ 152 points |
| 5,200–5,550 | Debit spread profit is locked in; the naked puts start moving into the money | Profit begins eroding |
| Below 5,200 | Debit spread profit stays fixed, but the two uncovered puts lose 2 points for every 1-point drop | **The loss zone steepens sharply** |

That last row is where the real risk lives. Below 5,200, there's no long put left to offset the two naked contracts, so every additional point SPX falls costs 2 points (2 contracts × $100). The debit-spread range has a 1x loss slope; this range has a 2x slope. Taken to its logical extreme, if SPX fell all the way to zero, the loss would be effectively uncapped — the single biggest structural difference from a credit spread or iron condor, where the maximum loss is fixed the moment you open the trade.

## How This Connects to Vanna/Charm and Skew

This structure shares a premise with Lesson 59 on [vanna and charm exposure](/en/strategies/vanna-charm-dealer-flow/): in a market that's grinding higher or holding range quietly, far-dated implied volatility on deep out-of-the-money puts tends not to collapse quickly, which keeps the premium on those two naked puts relatively stable to collect. At the same time, as covered in Lesson 95 on [volatility skew and risk reversals](/en/strategies/volatility-skew-risk-reversal/), that same put skew is the market's own pricing of crash risk. The premium a 1-1-2 collects isn't free money — it's compensation for taking on exactly the tail risk that skew is pricing in.

## Standard vs. Defined-Risk: Two Ways to Handle the Tail

Traders uncomfortable with carrying two naked short puts often swap that leg for a **put spread** instead — buying an additional, even-lower-strike put underneath the two short puts to cap the downside. The two versions compare like this:

| | Standard 1-1-2 (naked) | Defined-risk 1-1-2 (spread) |
|---|---|---|
| Structure of leg 3 | No long put underneath — fully naked | An extra long put caps the width below |
| Credit collected | Larger | Smaller, reduced by the extra long put's cost |
| Downside risk | Theoretically uncapped (down to zero) | Fixed at the added strike |
| Margin required | Higher, because of the naked legs | Lower — defined risk reduces the margin |
| Best suited for | Traders who actively monitor and adjust | Traders who want the tail risk engineered away structurally |

Tom King's original version leans toward the naked structure, but it was designed with the explicit assumption that the position gets adjusted or rolled as soon as it's tested — not held passively into a crash. If that assumption breaks down (a weekend gap, a liquidity crunch that prevents a timely exit), the naked leg's risk shows up in full.

## Management Rules and Pitfalls

- **Treat "90%+ win rate" claims with caution.** Selling the leg-3 puts around 5 delta implies roughly a 5% chance of finishing in the money, by the standard delta-as-probability shortcut covered in Lesson 58. But that's a model-based estimate, not a guarantee — and critically, the win-rate number alone says nothing about how large that rare 5% loss can get because of the uncapped leg.
- **Set an adjustment trigger before you enter.** A commonly cited rule of thumb is to start rolling or de-risking as soon as the short put 1 strike (the debit spread's short leg) comes under pressure — either rolling the whole structure down and out, or buying back just the two naked puts to remove the open-ended risk first. Deciding the loss level that triggers action ahead of time matters more here than in most strategies, because a real selloff moves fast enough that in-the-moment judgment tends to break down.
- **Index options are preferred for structural reasons.** SPX and similar cash-settled, European-style index options can't be exercised early, removing the assignment risk that comes with American-style single-stock options. Replicating this structure on individual stocks adds that extra risk on top of everything else.
- **Don't underestimate the margin requirement.** The naked legs mean brokers typically demand meaningfully more maintenance margin than a comparable iron condor. The credit collected can look small relative to how much capital actually gets tied up.
- **Watch for correlated risk across multiple positions.** It's common to see this structure laddered across several expirations as a recurring income strategy, which means a single sharp, broad market decline can hit several open positions simultaneously rather than just one. As covered in Lesson 144 on [Monte Carlo simulation](/en/strategies/monte-carlo-simulation-risk-of-ruin/), it's worth evaluating this at the portfolio level — overall risk of ruin — rather than looking only at a single trade's win rate.

## FAQ

### Why is the 1-1-2 strategy usually run on SPX?
SPX is cash-settled and European-style, so there's no early-assignment risk, and its pronounced put skew tends to make the two naked short puts' premium rich enough to fully offset the debit spread. The structure can be replicated on an ETF like SPY, but that adds back the early-assignment risk that comes with American-style options.

### Do the two short puts in leg 3 have to stay naked?
No. As the comparison table above shows, adding one more long put at a lower strike turns it into a defined-risk version with a fixed maximum loss. The tradeoff is a smaller net credit — a chunk of the "nearly free" appeal goes away along with the uncapped risk.

### Is this better than an iron condor or a plain credit spread?
It's not really a question of better or worse. An iron condor caps risk on both sides but usually collects less credit; a 1-1-2 leans more bearish, can collect more credit, and pays for that with open-ended tail risk on the downside. Which one fits depends on how much of that tail risk you're actually prepared to carry.

## Summary

- The 1-1-2 strategy pairs a long put and a short put (an ordinary bear put spread) with two further out-of-the-money naked short puts, turning the whole four-leg position into a net credit.
- That's possible because of index put skew: far out-of-the-money puts price in disproportionately rich premium relative to their delta, and selling two of them doubles up on that premium.
- The payoff is best in a moderate decline-to-sideways range, but below the leg-3 strike, the two naked puts double the loss slope and the downside is theoretically uncapped.
- Swapping leg 3 for a put spread instead of naked puts removes the uncapped tail risk, at the cost of a smaller credit.
- A headline "90%+ win rate" is a model-based estimate, not a guarantee — and it says nothing about how large the rare loss can be once the naked leg is in play, which is the number that actually completes the risk picture.
