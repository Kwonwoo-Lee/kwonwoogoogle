---
slug: tips-breakeven-inflation-trade
title: "Breakeven Inflation Trade: Betting on Inflation Expectations With TIPS vs. Treasuries"
description: "The breakeven inflation rate is the TIPS-vs-Treasury yield gap that lets you trade inflation expectations directly."
order: 130
updated: 2026-11-30
keywords: ["breakeven inflation trade", "TIPS vs Treasury strategy", "how to trade inflation expectations", "breakeven inflation rate explained", "TIPS ETF strategy", "5-year 5-year forward inflation", "real yield vs nominal yield", "CPI surprise trade"]
seo_audited: 2026-11-30
---

## The Bond Market Publishes an Inflation Forecast Every Day

[Lesson 69](/en/strategies/fomc-cpi-news-trading/) already covered how markets react the moment CPI actually prints. But CPI only lands once a month. In between, the bond market is quietly pricing its own running estimate of future inflation, updating it second by second. That number is the **breakeven inflation rate (BEI)** — the gap between the yield on an ordinary ("nominal") Treasury and the yield on a Treasury Inflation-Protected Security (TIPS) of the same maturity. It's effectively a crowd-sourced inflation forecast, except the crowd is putting real money behind every tick. This lesson covers what the number actually measures, why it falls directly out of how TIPS are built, and how traders turn it into an actual position — along with the traps that make it easy to misread. It sits in the same family as [the yield curve steepener/flattener trade](/en/strategies/yield-curve-steepener-flattener/) (Lesson 100) in that both trade a spread rather than an outright direction, but here the spread being traded is the market's inflation view itself, not a maturity gap.

## What the Breakeven Rate Actually Is

The formula is short:

**Breakeven inflation = Nominal Treasury yield − TIPS yield (real yield)**

Say the 10-year nominal Treasury yields 4.30% and the 10-year TIPS yields 1.90%. The 10-year breakeven is 4.30% − 1.90% = 2.40%. That number is the inflation rate at which an investor would have made exactly the same return holding either bond over the next ten years — the literal "break-even" point the name refers to. If realized CPI comes in above 2.40% annualized over that stretch, the TIPS holder wins; if it comes in below, the nominal bondholder wins.

## Why It Works: TIPS Principal Is Built to Track CPI

The reason this spread means anything comes down to how TIPS are structured. A nominal Treasury's face value is fixed at $1,000 for its entire life, and every coupon is that fixed face value times a fixed rate. A TIPS, by contrast, has its principal adjusted periodically to track the CPI-U (Consumer Price Index for All Urban Consumers). When prices rise, TIPS principal rises with it — and so does the coupon payment, since it's calculated off the adjusted principal. When prices fall, principal can shrink, but a deflation floor guarantees repayment of at least the original issuance face value at maturity.

Because TIPS holders already carry built-in protection against rising prices, they're willing to accept a lower yield (the real yield) than nominal bondholders, who are fully exposed to inflation eating into their fixed payments and demand extra compensation for it. The gap between the two, then, isn't a pure inflation forecast — it's better understood as the sum of three things: the market's **average expected inflation** over the bond's life, an **inflation risk premium** compensating for the chance inflation surprises to the upside, and a **liquidity premium** reflecting that TIPS trade in a thinner, less liquid market than nominal Treasuries. Treating the raw breakeven number as "the market's CPI forecast" slightly overstates the case — it's a forecast with a few premiums layered on top.

## Different Maturities Tell Different Stories: 5-Year vs. 5-Year, 5-Year Forward

Breakeven rates don't move in lockstep across maturities. The 5-year breakeven reacts sharply to near-term shocks — an oil spike or a hot CPI print moves it fast — while the 10- and 30-year breakevens lean more on confidence in the central bank's longer-run inflation anchor. One measure the Fed is widely understood to watch closely is the **5-Year, 5-Year Forward Breakeven Inflation Rate**, derived from the 5-year and 10-year breakevens to isolate the market's expected average inflation over the five-year window that starts five years from now. The point of constructing it that way is to filter out today's noise — a spike in gasoline prices, say — and look only at whether the market's long-run inflation anchor itself is drifting.

| Measure | What it's sensitive to | Typical volatility | Main use |
|---|---|---|---|
| 5-year breakeven | Oil, food, recent CPI surprises | Relatively high | Short-term CPI-driven trades, event drift |
| 10-year breakeven | Medium-term policy credibility | Moderate | General rate positioning |
| 5y5y forward breakeven | The "pure" shift in long-run inflation anchoring | Relatively low, grinds slowly | Gauging Fed credibility, long-run macro views |

<figure class="diagram">
  <img src="/static/img/charts/en/tips-breakeven-inflation-trade.svg" alt="A chart showing the nominal Treasury yield line sitting above the TIPS real yield line across 5-year, 10-year, and 30-year maturities, with the vertical gap between them labeled as the breakeven inflation rate, and a bar panel below comparing how that gap widens on a hot CPI surprise and narrows on a cool one" loading="lazy">
  <figcaption>The vertical distance between the nominal yield line (blue) and the TIPS real yield line (orange) is the breakeven rate — it widens or narrows depending on whether CPI surprises hot or cool (bottom panel).</figcaption>
</figure>

## Building the Trade: Institutional vs. Retail

Betting the breakeven widens (rising inflation expectations) means buying TIPS and selling a duration-matched nominal Treasury; betting it narrows means doing the reverse. The same DV01-neutral logic from [Lesson 100](/en/strategies/yield-curve-steepener-flattener/) applies here — the goal is to cancel out a parallel move in real and nominal yields so only the change in the spread between them drives the P&L.

| Approach | Institutional: long cash TIPS + short Treasury futures (duration-matched) | Retail: TIPS ETF tilt / ETF pair trade |
|---|---|---|
| How it's built | Buy cash TIPS, sell nominal Treasury futures (ZN/ZB) sized to match DV01 | Buy TIP (broad TIPS ETF) or STIP (short-duration TIPS ETF); optionally pair against selling IEF/TLT |
| Precision | Duration can be matched closely | Only approximate, based on ETF duration |
| Shorting the nominal leg | Straightforward via futures | Requires an inverse bond ETF or a margin short |
| Accessibility | Mostly professional, futures account required | Available through an ordinary brokerage account |
| Typical use | A clean, isolated breakeven spread trade | Tilting a portfolio toward or away from an inflation view |

For most retail investors, a full pair trade is more trouble than it's worth. A simpler, more realistic approach is tilting: increase TIP/STIP exposure when you think inflation will run stickier than the market expects, and lean toward nominal Treasuries or cash-like instruments when you expect inflation to cool faster than priced in.

## A Worked Example (Illustrative, Not Live Market Data)

The following is a **hypothetical, illustrative example** meant only to show how the spread reacts to a CPI surprise — it is not a live quote. Suppose the 10-year nominal Treasury yields 4.30% and the 10-year TIPS yields 1.90%, for a breakeven of 2.40%. CPI then comes in meaningfully hotter than consensus. The nominal yield rises to 4.38% on renewed inflation concern, while the TIPS yield actually dips slightly to 1.88% as real-rate expectations ease. The new breakeven is 4.38% − 1.88% = 2.50%, a 10-basis-point widening.

A position built to profit from a widening breakeven — long TIPS, short a duration-matched nominal Treasury — gains on both legs here: the TIPS leg gains as the real yield falls (bond prices rise), and the short nominal leg also gains as the nominal yield rises (bond prices fall on the short position). The roughly 10bp of spread widening flows through almost directly as P&L. Had CPI instead surprised to the downside and the breakeven narrowed, the same position would have lost money. These figures are illustrative assumptions used to show the mechanic, not a reproduction of actual historical yields.

## Risks and Traps You Need to Know

- **Liquidity premium can distort the signal.** TIPS trade in a thinner market than nominal Treasuries, and in a genuine liquidity scramble — the 2008–2009 financial crisis is the most commonly cited example — TIPS can get dumped for cash regardless of the inflation outlook, causing breakevens to collapse for reasons that have nothing to do with where inflation expectations actually stand.
- **Indexation lag is real.** TIPS principal adjustments reference CPI data from roughly two to three months earlier, not in real time. When inflation is changing direction quickly, this lag can create a gap between the protection TIPS actually deliver and what the market price implies.
- **The breakeven isn't a pure forecast.** Because it bundles in an inflation risk premium and a liquidity premium, taking the raw number at face value as "the market's expected average CPI" tends to overstate true expected inflation somewhat.
- **Real-yield risk doesn't disappear.** Without a tightly duration-matched hedge, a broad move in real yields — unrelated to inflation at all — can still move the position.
- **Shorting the nominal leg is hard for retail investors.** Most individual investors can't easily short a nominal Treasury directly, so retail exposure tends to be a directional tilt via TIPS ETFs rather than an isolated breakeven spread, which means it stays exposed to the overall direction of rates as well.

## FAQ

### Does the breakeven rate always equal actual future inflation?
No. It's the market-implied rate at which TIPS and nominal Treasuries would deliver identical returns, and realized CPI can land above or below it. Because the breakeven also embeds an inflation risk premium and a liquidity premium, it's generally understood to run somewhat higher than a "pure" inflation forecast would.

### What's the easiest way for a retail investor to get TIPS exposure?
Buying a TIPS ETF — TIP for a broad-maturity basket or STIP for shorter-duration exposure — through an ordinary brokerage account is the most accessible route. Note that this alone doesn't replicate shorting nominal Treasuries, so it functions more as a directional inflation tilt than a pure, isolated breakeven spread trade.

### Why look at the 5-year, 5-year forward breakeven specifically?
A short-term shock like an oil spike shows up fast in the 5-year breakeven, but that's a separate question from whether the market's long-run inflation anchor is actually shifting. The 5y5y forward measure is widely used to filter out that near-term noise and isolate the "pure" change in long-horizon inflation expectations — which is why it gets cited as a Fed credibility gauge.

## Summary

- The breakeven inflation rate equals the nominal Treasury yield minus the TIPS yield, marking the inflation rate at which both bonds would deliver identical returns.
- It exists because TIPS principal adjusts with CPI while nominal Treasury principal is fixed — the yield gap is the market's required compensation for taking on, or being protected from, that inflation exposure.
- Short-maturity breakevens react to near-term shocks, long-maturity breakevens lean on policy credibility, and the 5y5y forward breakeven is used specifically to strip out short-term noise and isolate the long-run anchor.
- Institutions build precise, duration-neutral breakeven spreads with cash TIPS and Treasury futures; retail investors more often tilt exposure through TIP or STIP rather than running a true isolated spread.
- Liquidity-premium distortion, indexation lag, the risk-premium bias baked into the headline number, and residual real-yield risk all mean the breakeven rate should be read as an informed market estimate, not a guaranteed forecast of realized CPI.
