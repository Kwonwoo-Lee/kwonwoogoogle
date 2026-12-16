---
slug: rebalancing-bonus-shannons-demon
title: "The Rebalancing Bonus — How Shannon's Demon Profits Even When Prices Go Nowhere"
description: "Why periodically rebalancing a portfolio can generate real returns even when every asset in it ends back at its starting price, explained through the arithmetic-geometric mean gap and Shannon's Demon."
order: 267
updated: 2026-12-16
keywords: ["rebalancing bonus explained", "Shannon's Demon investing", "volatility harvesting portfolio", "arithmetic vs geometric mean returns", "portfolio rebalancing effect", "volatility drag explained", "asset allocation rebalancing return"]
seo_audited: 2026-12-16
---

## How Can You Make Money When Nothing Actually Changed?

Imagine a stock that doubles over the course of a year, then falls right back to exactly where it started. If you'd simply bought and held it, your return is a flat 0%. But now suppose you'd split your money 50/50 between that stock and cash, and rebalanced back to that 50/50 split every time the price moved. Strangely enough, that portfolio ends up with a real, positive gain — even though the stock itself went precisely nowhere. [The risk management lesson](/en/basics/risk-management-basics/) usually frames rebalancing as a discipline for keeping risk in check, but there's a stranger mathematical effect buried inside it: volatility by itself, with zero directional return, can become a genuine source of profit. This is commonly called the **rebalancing bonus**, or **volatility harvesting**, and the cleanest way to see it is through a thought experiment named after the founder of information theory, Claude Shannon — **Shannon's Demon**.

## Shannon's Demon — the Simplest Version of the Idea

Claude Shannon was a Bell Labs engineer who founded information theory, and he's said to have introduced this thought experiment in an MIT lecture. It's worth flagging upfront that this was never published as a formal paper under Shannon's own name — what's survived is secondhand lecture notes and anecdotes, later reconstructed into the story that circulates today. The name "Shannon's Demon" itself comes from writer William Poundstone's 2010 book, which is what made the example widely known.

The setup is simple. Take $1,000,000 and split it evenly: $500,000 into a volatile stock, $500,000 into cash. Suppose the stock then doubles. The stock position is now worth $1,000,000, cash is still $500,000, so the total portfolio is $1,500,000 — split roughly 67% stock, 33% cash. Rebalance back to 50/50, and you sell off $250,000 worth of stock, moving it into cash, leaving $750,000 in each. Now suppose the stock falls by half. The stock position drops to $375,000, cash stays at $750,000, for a total of $1,125,000. Looking only at the stock's price, it doubled and then halved — a perfect round trip back to where it started, which means a pure buy-and-hold position in that stock alone would show exactly 0% return. Yet the rebalanced portfolio grew from $1,000,000 to $1,125,000 — a 12.5% gain. The price went nowhere, and yet the money grew, which looks like a contradiction at first glance.

## Why This Is Possible — The Gap Between Arithmetic and Geometric Means

The mechanism behind this is the gap between the **arithmetic mean** and the **geometric mean**. Suppose an asset returns +100% in year one and −50% in year two. The arithmetic average of those two numbers is (100% + (−50%)) ÷ 2 = 25%, which looks like a healthy return. But what actually governs how your money compounds is the geometric mean. $1,000,000 doubled to $2,000,000 and then halved back to $1,000,000 — the real, compounded return is exactly 0%. The larger the volatility, the wider this gap grows, and it's commonly called **volatility drag**. Under the common assumption that returns are roughly normally distributed, a widely used approximation captures the relationship:

> Geometric return ≈ Arithmetic return − (volatility)² ÷ 2

This is best treated as a useful rule-of-thumb approximation under specific assumptions, not an exact identity that holds in every case. What matters is the direction it points to: the larger the volatility, the wider the gap between the arithmetic average and the geometric return you actually end up pocketing — and if you just sit still and hold, that gap is pure loss. Rebalancing changes how that volatility gets processed. By repeatedly, mechanically selling off part of whatever just rose and buying more of whatever just fell, rebalancing redirects a portion of what would otherwise be pure volatility drag back into the portfolio's own compounded growth. No forecasting or timing is involved at all — the effect emerges purely from the rule "return to the target weights," which is the core of the idea.

## What Makes the Bonus Larger — Volatility and Correlation

This effect doesn't show up equally for every pair of assets, and economist David Luenberger formalized the conditions in a 1998 book under the name **volatility pumping**.

- **Each asset's volatility has to be large enough.** If both assets barely move, the gap between arithmetic and geometric returns is tiny to begin with, leaving little for rebalancing to recapture.
- **Correlation between the assets has to be low or negative.** As covered in [the lesson on correlation and diversification](/en/basics/correlation-and-diversification/), if two assets move in lockstep, there's never a moment where one has risen while the other has fallen — so the "sell the winner, buy the loser" mechanism simply has nothing to act on. The assets need to peak and trough at different times for rebalancing to generate both a sale and a purchase simultaneously.
- **Prices need to oscillate rather than trend persistently in one direction.** A price path with no clear trend, just repeated ups and downs, gives rebalancing repeated opportunities to sell relatively high and buy relatively low.
- **The cost of rebalancing — fees, taxes, bid-ask spreads — has to stay smaller than the bonus itself.** The mathematical effect can be real and still net out as a loss once trading costs exceed what it generates.

## Why It Shrinks in Practice — the Trend Trap and Real-World Costs

Shannon's Demon uses an extreme, idealized round trip to make the effect as visible as possible, but real asset prices rarely move in such a clean back-and-forth pattern. There's a real trade-off hiding underneath this. If an asset, instead of oscillating, follows a strong, sustained trend — say, a long and steady bull market — the picture changes. Because rebalancing systematically trims a position that keeps rising, it can actually underperform simple buy-and-hold during a period when that asset just keeps climbing. Some analyses have shown exactly this: a rebalanced portfolio holding a stock on a long, strong uptrend can lag a strategy that simply let that winning position ride. In other words, the rebalancing bonus works best in a "volatile but trendless" environment, and turns into an opportunity cost — giving up upside — whenever one asset dominates with a persistent uptrend.

Expectations about the size of this effect should also be kept modest. One Korean asset-allocation simulation comparing a stock (roughly 20% volatility) and a bond (roughly 6% volatility), rebalanced annually to a 50/50 split, found a bonus of only around 0.2 percentage points a year. That's a single illustrative estimate, not a figure that generalizes to every asset mix, but it points to something real: unlike the dramatic numbers in Shannon's Demon, the bonus in an actual diversified portfolio tends to be small. On top of that, more frequent rebalancing means more trading fees and, in taxable accounts, taxes on realized gains — costs that can eat up a meaningful share of an already-small bonus. That's part of why, in practice, many portfolios rebalance only when weights drift outside a tolerance band, or on a fixed but infrequent schedule like quarterly or semiannually, rather than constantly.

## A Concrete Example

Suppose two assets, A and B, have similar volatility but tend to rise and fall at different times. You split 10,000,000 won evenly — 5,000,000 won each — and rebalance back to 50/50 every quarter. In quarter one, A rises 20% while B falls 10%. Without rebalancing, that would leave you with 6,000,000 won in A and 4,500,000 won in B. With rebalancing, you trim the winner and top up the loser, ending the quarter with 5,250,000 won in each. In quarter two, the pattern flips: A falls 10% while B rises 20%. If you'd never rebalanced, last quarter's unbalanced position (6,000,000 won in A, 4,500,000 won in B) would become 5,400,000 won in A and 5,400,000 won in B, for a total of 10,800,000 won. But the portfolio that was rebalanced back to 5,250,000 won each ends the second quarter at 5,250,000 × 0.9 = 4,725,000 won in A and 5,250,000 × 1.2 = 6,300,000 won in B, for a total of 11,025,000 won. Both approaches delivered the exact same cumulative returns for A and B individually (roughly +8% and −2%, respectively) — yet the rebalanced path ends up with more money. That gap is the rebalancing bonus at work: the mechanical rule of trimming what rose to top up what fell, compounded over time.

## How This Differs From Diversification and Risk Parity

[The lesson on correlation and diversification](/en/basics/correlation-and-diversification/) covers how mixing assets with low correlation reduces a portfolio's overall volatility — that's a risk-reduction effect that holds to some degree even without any rebalancing at all. The rebalancing bonus goes a step further: it says that actively, periodically restoring those same low-correlation assets to fixed target weights can generate an additional expected return on top of the risk reduction, distinct from it. Where diversification is about using low correlation to cut risk, the rebalancing bonus is closer to converting volatility itself into return. [The risk parity lesson](/en/basics/risk-parity-all-weather-portfolio/) shares part of this same underlying mechanism — it also periodically adjusts weights across assets — but its goal is to equalize each asset's contribution to total portfolio risk, not to directly target the gap between arithmetic and geometric returns. The three ideas start from different goals, but they're connected by the same basic action — periodically restoring target weights — which can simultaneously produce risk management, risk balancing, and a modest conversion of volatility into return.

## What Investors Should Take From This

The takeaway from the rebalancing bonus isn't "seek out more volatile assets and rebalance them more aggressively" — that would be a trading signal, which is not the point here. The real value is in adding a new lens to something investors often treat as a tedious bookkeeping chore: restoring a portfolio to its target weights after prices have drifted. Among volatile, low-correlation assets, that same chore can be a modest, mathematically real source of additional return. But the exact same mechanism flips into an opportunity cost whenever one asset keeps rising on a strong, sustained trend — and that asymmetry has to be understood alongside the upside. In the end, the rebalancing bonus isn't a free lunch. It's better understood as the return side of a trade-off: accepting volatility while deliberately giving up any directional bet on which asset wins.

## Takeaway

- The rebalancing bonus (volatility harvesting) is the gain a portfolio can earn purely from periodically restoring target weights, even when prices end up flat or trendless overall. Shannon's Demon is the simplest thought experiment illustrating this.
- The mechanism is the gap between arithmetic and geometric mean returns — volatility drag. Left alone, this gap is pure loss, but rebalancing's mechanical "sell the winner, buy the loser" rule redirects part of that drag back into the portfolio's compounded growth.
- The bonus grows larger when each asset's volatility is high, correlation between assets is low or negative, prices oscillate rather than trend, and rebalancing costs stay smaller than the bonus itself.
- In real diversified portfolios, the bonus can be as small as roughly 0.2 percentage points a year, and it can flip into an opportunity cost — foregone upside — whenever one asset is on a strong, sustained uptrend.
- Diversification uses low correlation to reduce risk; the rebalancing bonus uses that same low-correlation structure to convert volatility itself into return — related ideas, but distinct effects.

## FAQ

### Is Shannon's Demon an actual, proven investment strategy?
It's better understood as a thought experiment designed to make the rebalancing-bonus mechanism as visible as possible, not a validated strategy. Claude Shannon never published it as a formal paper — it survives mainly as lecture anecdotes — and real market prices don't move in the clean round trips the example uses, so the effect's actual size in practice is far smaller and far less certain.

### Does rebalancing more frequently always produce a bigger bonus?
Not necessarily. More frequent rebalancing captures volatility more finely, but it also multiplies trading fees and, in taxable accounts, realized-gain taxes. That's why many portfolios use a tolerance-band approach — rebalancing only once weights drift outside a set range — instead of rebalancing on every price move, to balance the bonus against its costs.

### Does the rebalancing bonus show up in every asset combination?
No. If two assets move almost perfectly together, there's rarely a moment where one has risen while the other has fallen, so there's little for rebalancing to capture. And if one asset is on a strong, sustained uptrend, rebalancing can actually reduce returns relative to simply holding, since it keeps trimming the position that's doing the best.

> ⚠️ This article is for informational and educational purposes only and is not investment advice. Decisions about rebalancing frequency, asset allocation, or whether to trade at all should be made carefully based on your own financial situation and goals, and all investment decisions remain the investor's own responsibility.
