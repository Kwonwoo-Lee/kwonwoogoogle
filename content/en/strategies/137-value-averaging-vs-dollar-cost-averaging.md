---
slug: value-averaging-vs-dollar-cost-averaging
title: "Value Averaging vs. Dollar-Cost Averaging: Targeting a Value Path Instead of a Fixed Amount"
description: "Value averaging adjusts what you invest to hit a target value each period, unlike DCA's fixed amount — see the real trade-offs."
order: 137
updated: 2026-12-07
keywords: ["value averaging", "value averaging vs dollar cost averaging", "what is value averaging", "dollar cost averaging alternative", "value averaging formula", "value averaging pros and cons", "target value investing strategy", "DCA vs VA returns"]
seo_audited: 2026-12-07
---

## What Value Averaging Actually Is: A Different Question Than DCA

"Invest the same amount every period" is the entire idea behind **dollar-cost averaging (DCA)**. **Value averaging (VA)**, formalized by Harvard economist Michael Edleson in 1988, asks a different question. DCA fixes how much goes in each period and lets the resulting portfolio value float with the market. VA fixes what the portfolio value should be each period, then works backward to figure out how much you need to buy — or sell — to land on that number.

On the surface both look like "invest on a schedule," but the amount actually traded each period is completely different once prices move. DCA puts in the same dollar amount no matter what the price did. VA buys more than usual when the portfolio falls short of its target, and buys less — or sells some back — once a rally pushes the portfolio past its target. [Lesson 122 on averaging down vs. pyramiding](/en/strategies/averaging-down-pyramiding/) covered deciding whether to add to a position based on price. This lesson covers a system that adjusts the dollar amount itself, by rule, based on price.

## The Formula: Solving for the Buy or Sell Amount From a Target Value

The execution rule behind VA is simple:

```
This period's trade = target value (this period) − current market value of the holding
```

The hard part is choosing the target path. The most common simplified version — a rule of thumb, not a rigorous formula — is a linear path: the target value rises by a fixed dollar amount every period. Commit to raising the target by $300 a month, for example, and the schedule becomes $300 after month one, $600 after month two, $900 after month three, and so on. Edleson's original model layers in an assumed growth rate so the target compounds a bit faster than a straight line, but because that growth-rate assumption can simply be wrong, the plain linear path is often recommended as the more conservative, easier-to-reason-about version in practice. Either way, the target has to be locked in before investing starts. Adjusting the target after seeing a given month's price defeats the entire point of the rule.

<figure class="diagram">
  <img src="/static/img/charts/en/value-averaging-vs-dollar-cost-averaging.svg" alt="Left panel shows dollar-cost averaging, where the invested amount stays the same fixed bar height every month regardless of price; right panel shows value averaging, where the bar grows taller in months the price falls and dips below the baseline into a sell in months the price rises sharply" loading="lazy">
  <figcaption>DCA invests the same amount every period regardless of price. VA buys more when the portfolio falls short of its target and sells back down to target once a rally pushes it past that level.</figcaption>
</figure>

## Why Buying More When It's Cheap and Less When It's Expensive Actually Works

What makes VA interesting is that it mechanically enforces "buy low, sell high" — the single most common piece of investing advice there is — without requiring any forecasting or market-timing skill. Comparing a fixed target line against the actual value does the work automatically: a month where the price falls triggers "you're below target, buy more"; a month where the price jumps triggers "you're above target, buy less or sell." It's the same underlying mechanism that makes periodic rebalancing of a 60/40 portfolio sell winners and buy losers — VA just applies that logic across time instead of across asset classes.

Behaviorally, VA is solving a specific, well-documented problem. People tend to buy less when prices fall, out of fear the decline continues, and buy more when prices rise, chasing the feeling that more gains are coming. That instinct serves trend-followers fine, but it's the exact opposite of what a long-term accumulator actually wants, which is to load up when prices are cheap. VA hands that decision to a formula decided in advance, turning "buy more in a selloff, buy less in a melt-up" from a feeling into a rule that executes the same way regardless of what the news says that week.

None of this comes free, though. Running VA properly requires a **cash reserve** sized to cover periods where the market drops sharply and the formula calls for a much larger buy than usual. The cash raised from selling back down to target during rallies is what's supposed to refill that reserve — but during a long uptrend, that cash simply piles up, sitting uninvested for extended stretches. That idle cash earning close to nothing is exactly the mechanism behind the trade-off covered next.

## Value Averaging vs. Dollar-Cost Averaging, Side by Side

| | Value Averaging (VA) | Dollar-Cost Averaging (DCA) |
|---|---|---|
| What's fixed | The target portfolio value each period | The dollar amount invested each period |
| Trade size | Variable — recalculated every period from the price | Constant — the same every period |
| Behavior in a drop | Invests more to close the gap to target | Invests the same fixed amount |
| Behavior in a rally | Invests less, or sells back down to target | Invests the same fixed amount |
| Operational complexity | Requires a calculation every period and a standing cash reserve | Fully automatable with a recurring transfer |
| Psychological difficulty | Selling into a rally fights the instinct to keep riding it | Lower — the same action repeats regardless of price |
| Taxes and fees | Frequent sells during uptrends generate more taxable events and fees | Buy-only — minimal taxable events |
| Where it tends to shine | Choppy, range-bound, or recovering markets | Markets that trend steadily in one direction |

The row worth sitting with is "where it tends to shine." VA's buy-more-when-cheap mechanism helps in choppy markets, but in a market that just keeps rising, that same mechanism keeps shrinking the amount of capital actually deployed — which creates a counterintuitive result worked through numerically next.

## Two Worked Scenarios

These are simplified, illustrative numbers meant to show the mechanics — not a verified backtest. Both start from a $300 baseline, and VA's target value rises linearly by $300 every period.

### Scenario A: A Choppy Market That Dips and Recovers

Say the price moves $100 → $90 → $80 → $95 → $110 → $100 over six months — a drawdown followed by a full recovery.

| Period | Price | DCA invests | VA trades |
|---|---|---|---|
| 1 | $100 | $300 | $300 |
| 2 | $90 | $300 | $330 (buy more) |
| 3 | $80 | $300 | $366.67 (buy more) |
| 4 | $95 | $300 | $131.25 (buy less) |
| 5 | $110 | $300 | $110.53 (buy less) |
| 6 | $100 | $300 | $436.36 (buy more) |

By month six, with the price back at $100, DCA has put in a cumulative $1,800 and ends with a portfolio worth $1,896.85 — a +5.38% return, at a $94.89 average cost per share. VA put in only $1,674.81 total, and by design lands exactly on its $1,800 target — a +7.48% return, at a $93.04 average cost per share. VA comes out ahead on both the return and the average cost, despite investing less total capital, because the extra buying it did during the dip paid off once the price recovered.

### Scenario B: A Steady Bull Run (+10% a Month, No Pullback)

Now say the price climbs steadily from $100 to $161.05 over six months, up 10% every period with no dip at all.

| Period | Price | DCA invests | VA trades |
|---|---|---|---|
| 1 | $100 | $300 | $300 |
| 2 | $110 | $300 | $270 (buy less) |
| 3 | $121 | $300 | $240 (buy less) |
| 4 | $133.10 | $300 | $210 (buy less) |
| 5 | $146.41 | $300 | $180 (buy less) |
| 6 | $161.05 | $300 | $150 (buy less) |

By month six, DCA has put in $1,800 total and ends with $2,314.68 — a +28.59% return and a $514.68 dollar gain. VA put in only $1,350 and lands on its $1,800 target — a +33.33% return, but only a $450 dollar gain. **VA wins on percentage return, but DCA wins on the actual dollar amount in the account.** Because VA kept shrinking its investment every month as the rally continued, roughly $450 of capital never made it into the market at all — and missed out on the ~28.6% return that capital would have earned sitting in DCA instead.

## The Catch: Cash Reserves, Taxes, and Winning the Rate While Losing the Dollar Amount

Scenario B isn't a fluke — it's a structural feature of VA. Because the rule shrinks the trade size every period a rally continues, the longer a market trends in one direction, the smaller VA's total deployed capital gets relative to DCA. The return on that capital can still look higher, but since the capital base itself is smaller, the actual dollar profit can end up lower. Whether that trade-off is acceptable depends entirely on what the goal is: a higher percentage return, or a larger ending account balance. Those aren't always the same answer, and it's worth deciding which one matters before committing to either method.

Three real costs sit on top of that trade-off:

- **A standing cash reserve.** Covering a much-larger-than-usual buy during a sharp drop means that cash has to already be sitting somewhere accessible, not locked away. Cash waiting on the sidelines for that purpose earns little to nothing while it waits.
- **Taxes and fees from selling.** DCA is buy-only, so it generates almost no taxable events. VA regularly sells during uptrends, which means more frequent capital-gains events and transaction costs — a factor [Lesson 117 on tax-loss harvesting](/en/strategies/tax-loss-harvesting-wash-sale/) covers from the other direction. Ignore the tax drag, and VA's theoretical edge can shrink once measured after tax.
- **Limited, mixed real-world evidence.** Edleson's original work and some later analyses found VA can lower the average cost per share over long periods, but whether that result holds consistently across every kind of market remains genuinely debated among academics and practitioners. A backtest fitted to a specific historical stretch runs into the same overfitting risk covered in [Lesson 85 on walk-forward analysis](/en/strategies/walk-forward-analysis-overfitting/). Treat any claim that VA is mathematically guaranteed to outperform with real skepticism.

## Putting Value Averaging Into Practice

Running VA in practice means designing away as much room for in-the-moment emotion as possible, before the first trade.

1. **Lock in the target path in writing before investing starts.** Decide the per-period target increase (and whether to layer in an assumed growth rate) up front, then follow the formula exactly as written.
2. **Decide the cash reserve's size and where it sits.** Proceeds from sells and any additional standing reserve need a home — a money-market account or short-term bond fund, for instance — that's actually accessible when the formula calls for a large buy.
3. **Cap the size of any single trade.** A long enough drawdown can call for an outsized buy in a single period; set a maximum per-period contribution relative to income or total assets ahead of time.
4. **Factor in sell frequency and account type.** VA's real-world edge looks very different in a taxable account versus a tax-advantaged one, given how often it triggers sells.
5. **Blending the two is a legitimate option.** Automating most of the contribution (say, 70%) through DCA and running only the remainder (30%) through VA rules is a common way to keep most of the discipline while cutting most of the complexity.

## FAQ

### Is value averaging always better than dollar-cost averaging?
No. In a choppy market like Scenario A, VA can beat DCA on both percentage return and dollar gain. In a steady uptrend like Scenario B, VA's shrinking contributions mean it can post a higher percentage return while still ending with a smaller dollar gain than DCA.

### Can you run value averaging without much spare cash?
Technically yes, but at some point a sharp drop will call for a much larger contribution than usual. Without a cash reserve to cover that, the rule can't actually be followed — the investor ends up improvising something closer to DCA anyway, which erases the reason for choosing VA in the first place.

### Does value averaging still help in a sustained downturn?
VA keeps requiring bigger buys the longer a decline continues, since the gap to target keeps widening. That works out well for a temporary dip followed by a recovery — the scenario VA is built around. In a structural decline with no recovery in sight, the capital required can grow to an uncomfortable size, and the underlying assumption the method depends on simply doesn't hold.

## Summary

- Value averaging (VA) fixes a target portfolio value and works backward to the trade size each period; dollar-cost averaging (DCA) fixes the trade size and lets the resulting value float.
- VA automatically buys more when prices fall and less — or sells — when prices rise past target, mechanically enforcing "buy low, sell high" the same way portfolio rebalancing does, just applied across time instead of across assets.
- In choppy, dip-and-recover markets, VA can beat DCA on both percentage return and dollar gain. In a steady uptrend, VA still shows a higher percentage return, but the shrinking contributions can leave it with a smaller actual dollar gain than DCA.
- Running VA well requires a cash reserve for sharp drawdowns, carries more tax and fee drag from frequent selling in uptrends, and rests on real-world evidence that is genuinely mixed rather than settled.
- In practice, locking in the target path, the cash reserve, and a per-trade cap before investing starts — and optionally blending VA with DCA — keeps most of the discipline without most of the complexity.
