---
slug: fed-funds-futures-fedwatch
title: "Fed Funds Futures and the CME FedWatch Tool: How to Trade the Market's Rate-Cut Odds"
description: "How 30-Day Fed Funds futures convert into CME FedWatch rate-cut probabilities, a worked hand calculation, and how traders position around the dot-plot gap."
order: 135
updated: 2026-12-05
keywords: ["CME FedWatch tool", "Fed funds futures trading", "how to read Fed rate cut probability", "30-day fed funds futures ZQ", "FOMC rate cut odds", "trading Fed funds futures", "implied probability of a rate cut", "fed funds futures vs dot plot"]
seo_audited: 2026-12-05
---

## A Probability You Can Actually Price From a Futures Contract

Most of the lessons in this course either react to price directly or back out sentiment from options and positioning data. Fed funds futures work differently: they let you back out a market-implied **probability** for the Fed's next rate decision, expressed as a clean percentage, days or weeks before the meeting happens. Through the 2025–2026 stretch — with the Fed cutting, holding, and restarting cuts against a backdrop of sticky inflation prints and a cooling labor market — the CME FedWatch Tool, built on these futures, became one of the most-screenshotted charts in financial media, and traders increasingly work with the raw futures themselves, not just the published percentage, to position ahead of FOMC meetings. This lesson covers how the pricing mechanics actually work, how to turn a futures price into a probability by hand, how traders use the gap between market pricing and the Fed's own projections to build a position, and the real limits of treating a market price as a forecast.

## How a Fed Funds Future Turns a Rate Decision Into a Number

The underlying instrument is the **30-Day Federal Funds futures contract** (ticker ZQ, traded on the CME's Chicago Board of Trade). Each contract settles in cash against the **average daily effective federal funds rate (EFFR)** realized over its entire delivery month — not a single snapshot, but the full month's average. The contract is quoted the same way Eurodollar and SOFR futures are: **price = 100 minus the average expected rate**. A ZQ contract trading at 96.20 is pricing an average effective rate of 3.80% for that contract month.

That one convention is the whole trick behind CME FedWatch. Because an FOMC meeting almost never falls on the first day of a month, a given contract month splits into a known segment (the days before the meeting, where the current effective rate is already locked in) and an unknown segment (the days after the meeting, where the rate depends on what the Fed decides). The futures price is a blend of both. CME's FedWatch methodology isolates the unknown segment algebraically, solves for the implied post-meeting rate, and then expresses that implied rate as a probability-weighted mix of the realistic 25-basis-point outcomes — hold, one cut, or, less often, two.

## Doing the Math Yourself: A Worked Example

The numbers below are a simplified, hypothetical illustration of the mechanic — not a live market quote, and not CME's full published methodology, which also blends in adjacent contract months for added precision. Treat this as a way to understand the logic, then check the live CME FedWatch page for current odds.

Assume:

- The current effective fed funds rate is 3.87%, sitting within a 3.75%–4.00% target range.
- At the next meeting, only two outcomes are realistically on the table: hold (EFFR stays near 3.87%) or a 25bp cut (EFFR moves to roughly 3.62%).
- The relevant contract month has 30 days, and the FOMC meeting falls after day 17 — so 17 days are "known" at 3.87%, and 13 days are "unknown," priced at some blended post-meeting rate R.
- The futures contract for that month trades at 96.19, implying an average rate for the whole month of 100 − 96.19 = 3.81%.

Solving for R:

17(3.87) + 13(R) = 30(3.81)
65.79 + 13R = 114.30
R ≈ 3.73%

Now express that blended rate R as a probability-weighted mix of the two discrete outcomes:

3.73 = p(3.62) + (1 − p)(3.87)
0.25p = 0.14
p ≈ 56%

So this hypothetical pricing implies roughly a 56% chance of a 25bp cut and a 44% chance of a hold. Real FedWatch calculations get more involved once three or more outcomes are plausible (hold, a 25bp cut, and a 50bp cut all at once), but the underlying logic — isolate the unknown days, solve for the implied rate, weight it against the realistic discrete outcomes — stays the same.

<figure class="diagram">
  <img src="/static/img/charts/en/fed-funds-futures-fedwatch.svg" alt="Grouped bar chart comparing CME FedWatch-style fed-funds-futures-implied probabilities for the next FOMC meeting across three outcomes — hold, a 25bp cut, and a 50bp cut — contrasting a hypothetical reading from one week earlier against today after new economic data arrived" loading="lazy">
  <figcaption>A hypothetical one-week shift in futures-implied odds: the hold probability fades while both the 25bp-cut and 50bp-cut bars rise after new data, showing how quickly Fed funds futures reprice.</figcaption>
</figure>

## Why the Market's Price and the Fed's Dot Plot Often Disagree

The Fed publishes its own rate-path expectations four times a year through the Summary of Economic Projections, visualized as the **dot plot** — each FOMC member's anonymous guess for where the policy rate lands at each year-end. Fed funds futures price something different: what traders, collectively, are willing to pay for exposure to that same rate path, updated every time new data lands.

These two numbers diverging isn't a sign that one side is "right" and the other "wrong." It reflects a few structural differences:

- **Dots are quarterly median guesses; futures are a tradable daily market.** The dot plot updates once a quarter; futures reprice within seconds of a hot CPI print or a weak payrolls number.
- **Futures prices bake in a risk premium, not just a forecast.** A trader paying for rate exposure demands some compensation for carrying the uncertainty, so the raw implied probability isn't a pure, unbiased forecast — a nuance similar to the one covered in [Lesson 100 on the 2s10s yield curve spread](/en/strategies/yield-curve-steepener-flattener/), where the term premium plays a comparable role at longer maturities.
- **The Fed's own communication is deliberately data-dependent.** Officials routinely say policy will follow incoming data rather than a fixed schedule, so the dots themselves are explicitly conditional — not a promise, any more than the futures-implied odds are.

When the gap between the two widens — say, the dots show two cuts next year while futures price in four — that spread itself becomes something traders position around, either by taking a view on which side moves toward the other, or by using duration (as in a steepener or flattener trade) to express the same idea with less dependency on any single meeting's outcome.

## Three Ways Traders Actually Use the Odds

1. **Outright directional futures positions.** A trader convinced the market is underpricing cut odds can buy ZQ futures for the relevant contract month directly, profiting if the effective rate comes in lower than what's currently priced in, independent of what stocks or bonds do that day.
2. **Calendar spreads across meetings.** Rather than betting on a single meeting's outcome, a trader can buy one contract month and sell another to bet on the **pace** of cuts — for example, betting the Fed cuts faster over the next two meetings than the market currently prices, without taking a view on the absolute end point.
3. **Sizing and hedging around known event risk.** Equity and options traders who don't want direct Fed funds futures exposure still use the FedWatch probability as an input: a near-100% priced-in outcome implies limited surprise risk heading into the statement, while a near-coin-flip reading — this lesson's worked 56/44 split is a good illustration — flags a meeting genuinely worth hedging or sizing down into, the same event-risk window covered from the equity side in [Lesson 129 on pre-FOMC drift](/en/strategies/pre-fomc-drift/).

## Reading the Odds vs. Trading the Curve Shape

| | Fed funds futures / FedWatch | 2s10s steepener/flattener (Lesson 100) |
|---|---|---|
| What it prices | The probability of a specific decision at a specific upcoming meeting | The shape of the entire yield curve across years, not one meeting |
| Time horizon | Weeks to a few months (the next 1–3 FOMC meetings) | Months to years |
| Primary driver | Near-term data surprises (CPI, payrolls) repricing the next decision | Term premium, issuance, and the market's view of the entire rate path |
| How a view gets expressed | Buying/selling ZQ contracts, or reading the probability as a sizing input | DV01-matched futures or an ETF spread between short- and long-maturity Treasuries |
| What moves it day to day | Fed speakers, inflation and labor data | Auction results, deficit headlines, long-run growth and inflation expectations |

They aren't competitors. A trader convinced the Fed cuts faster than priced in over the next few meetings might also run a bull steepener, since both views lean on the same underlying belief about the path of policy.

## The Real Limits of Treating a Futures Price as a Forecast

- **It's a risk-neutral price, not a prediction.** CME's own disclaimers are explicit that FedWatch probabilities reflect market pricing, not Fed guidance or a guaranteed outcome — the tool has been wrong before, including stretches where futures priced in cuts that didn't arrive on the schedule the market expected.
- **The 25bp-step assumption breaks down in genuinely uncertain meetings.** When a 50bp move is plausibly on the table alongside a 25bp move and a hold, the math requires weighting three or more outcomes instead of two, and small changes in assumptions can shift the resulting percentages meaningfully.
- **Liquidity and leverage cut both ways.** ZQ futures are a leveraged instrument — a relatively small margin controls a large notional position, so a surprise move against your position can produce losses larger than your initial outlay.
- **The probability can — and does — swing hard on a single data print.** A hotter-than-expected CPI report or a surprisingly strong payrolls number can move the implied odds by double-digit percentage points within minutes, exactly the kind of event-driven repricing covered in [Lesson 69 on trading FOMC and CPI releases](/en/strategies/fomc-cpi-news-trading/).
- **This isn't a tool for picking direction on stocks.** A high probability of a cut doesn't tell you whether equities rally or sell off on the news — that depends heavily on whether the cut is already priced in, and on why the Fed is cutting in the first place.

## FAQ

### Is the CME FedWatch percentage the same as the Fed's own forecast?

No. FedWatch is a market-implied probability built from Fed funds futures prices — essentially what traders are willing to pay for exposure to different rate outcomes. The Fed's own forecast is the quarterly dot plot, published separately, and the two can and do diverge, sometimes by a wide margin.

### Can retail traders actually trade Fed funds futures directly?

Yes, through a futures-enabled brokerage account — ZQ contracts trade on CME's exchange like any other futures product, though margin requirements and contract size make this a more specialized tool than buying a stock or ETF, and it carries real leverage risk.

### Why do the odds sometimes jump before any economic data comes out?

A Fed official's scheduled speech, meeting minutes, or even informal comments reported by financial media can shift the implied odds meaningfully, since any new signal about the Fed's thinking gets priced into the futures immediately, not just the scheduled data releases themselves.

## Summary

- Fed funds futures (ticker ZQ) settle against the average effective fed funds rate over their contract month, and because that month straddles a known pre-meeting segment and an unknown post-meeting segment, the futures price can be solved for an implied probability of the next rate decision.
- CME's FedWatch Tool automates this calculation; the simplified worked example in this lesson shows the same logic by hand, solving a hypothetical 56%/44% split between a cut and a hold from a single futures price.
- The gap between futures-implied odds and the Fed's own dot plot reflects real structural differences — a risk premium, data-dependent policy, and the mismatch between a quarterly forecast and a market price that updates in real time — and traders position around that gap directly.
- Futures-implied probabilities are a risk-neutral market price, not a guaranteed forecast; they can swing hard on a single data print and have been wrong about the pace of cuts before.
- This is a meeting-by-meeting probability tool, distinct from curve-shape trades like the 2s10s steepener/flattener, though the two views often reinforce each other.
