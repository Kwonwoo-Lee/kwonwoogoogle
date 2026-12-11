---
slug: equity-risk-premium-explained
title: "Equity Risk Premium Explained: Why Historical and Implied Estimates Give Different Numbers"
description: "How the equity risk premium you plug into CAPM and DCF is actually estimated, why historical and implied methods disagree, and what the 'equity premium puzzle' means for investors."
order: 257
updated: 2026-12-11
keywords: ["equity risk premium explained", "what is equity risk premium", "historical vs implied equity risk premium", "equity premium puzzle", "country risk premium Korea", "market risk premium estimation", "CAPM equity risk premium"]
seo_audited: 2026-12-11
---

## That Number You Plugged Into CAPM — Where Does It Actually Come From?

In [CAPM](/en/basics/capital-asset-pricing-model-capm/), the expected-return formula was "risk-free rate + beta × equity risk premium." That lesson used a government bond yield for the risk-free rate and a broker-supplied beta, but waved off the equity risk premium (ERP) itself with a line like "usually estimated from decades of historical excess stock returns." [DCF](/en/basics/discounted-cash-flow-dcf/) and [ROIC vs. WACC](/en/basics/roic-vs-wacc-value-creation/) leaned on the same quiet assumption when building a discount rate. Yet this single number is, in practice, the most sensitive input in the whole chain — analysts disagree on it constantly, and that disagreement alone can swing a company's calculated fair value substantially. This lesson looks at how the equity risk premium is actually estimated, why different methods produce meaningfully different numbers, and a decades-old puzzle in finance that this premium still hasn't fully resolved.

## What the Equity Risk Premium Actually Is

The equity risk premium is the extra return investors demand for putting money into the stock market as a whole instead of a risk-free asset like government bonds. Since equities are clearly riskier than government debt, it's reasonable to expect compensation for that extra risk above the risk-free rate. This isn't just an academic abstraction — it plugs directly into CAPM's expected-return formula and into the cost of equity that feeds a DCF discount rate, which ultimately drives the answer to "what is this company actually worth." Two analysts looking at the identical cash-flow forecast but using an ERP of 4% versus 7% will land on very different discount rates, and therefore very different fair values. The catch is that, unlike a stock price, this number isn't observable in real time — it has to be estimated, and two broad approaches have developed for doing so.

## The Historical Approach: Averaging Decades of Realized Excess Returns

The oldest and most intuitive method looks backward: how much more, on average, has the stock market actually returned than government bonds over a long stretch of history? Most of the widely cited research uses US market data going back to the early 1900s, and commonly cited historical equity risk premiums tend to cluster somewhere in the roughly 4%-to-7% range. That figure is not a fixed constant, though — it's highly sensitive to methodology. Whether you benchmark against long-term bonds or short-term Treasury bills, whether you use an arithmetic or geometric average, and which sample period you choose can all move the result meaningfully. Isolate just the 2000s, for example — a decade that included two severe bear markets — and the realized equity excess return over that window actually comes out negative. The deeper limitation of the historical approach is that "this is what happened" is no guarantee of "this is what will happen," and markets that survived a century without a catastrophic break (the US being the textbook case) can produce premium estimates that run higher than a true global average would, a form of survivorship bias.

## The Implied Approach: Working Backward From Today's Price

Partly to address those limits, a forward-looking alternative — the implied equity risk premium — has become the standard complement. The logic resembles solving for a bond's yield to maturity: a bond's price is observable, so you back out the yield that's consistent with it; an index's price is observable too, so the same trick can be applied. In the widely used approach popularized by NYU's Aswath Damodaran, you take the current index level, a consensus estimate of the cash flows the market as a whole is expected to pay out (dividends plus buybacks), and the current risk-free rate, feed them into a structure similar to the [dividend discount model](/en/basics/dividend-discount-model-ddm/), and solve backward for the discount rate — the implied ERP — that the current price is consistent with, given no other assumption errors. Because this method starts from today's price rather than history, it behaves completely differently: when prices have run up faster than expected cash flows, the implied premium reads low; when prices fall or fear spikes, the same cash-flow outlook produces a much higher implied premium. Damodaran's own monthly updates show the implied premium swinging over the decades from the low single digits to well over 10%, tracking market sentiment rather than any fixed historical average.

## Why the Two Methods Diverge — and Why It Matters

The historical and implied approaches often land several percentage points apart because they're answering fundamentally different questions. Historical ERP looks backward and asks "how much extra did stocks actually pay, on average, in the past?" Implied ERP looks forward and asks "what premium must the market be implicitly demanding right now for today's price to make sense?" This gap matters well beyond theory. Because the ERP flows directly into the discount rate through CAPM, changing just this one assumption — holding the exact same cash-flow forecast constant — can shift a calculated fair value substantially. A higher discount rate lowers the present value of future cash flows, so an analyst using a conservative (higher) ERP will tend to see the same company as more undervalued, while one using an optimistic (lower) ERP will see it as more overvalued. The practical habit worth building: when reading any valuation report's price target, check whether the ERP baked into it leans toward the long-run historical average or toward today's implied, price-derived figure — that choice alone can matter more than the discount-rate formula itself.

## The Equity Premium Puzzle — Why the Payoff Looks Too Good

In 1985, economists Rajnish Mehra and Edward Prescott raised an uncomfortable question. Standard economic models say the extra return investors should require for bearing stock-market risk ought to scale with how much that risk actually disturbs their real consumption. But historically, household consumption and GDP growth have been quite smooth, while the historically observed excess return on stocks has been far larger than that smooth consumption path alone would justify under plausible assumptions. Forcing the models to match the observed premium requires investors to display a degree of risk aversion well beyond what economists consider realistic — a mismatch between theory and observed market behavior now known as the **equity premium puzzle**. In the decades since, researchers have proposed various patches: pricing in the possibility of rare economic disasters, behavioral explanations rooted in loss aversion and how frequently investors check their portfolios, borrowing constraints, and tax effects among them — but no single explanation has fully closed the gap. The practical takeaway for investors isn't a resolution; it's a reminder not to treat the stock market's historically generous excess returns as some automatic, fully-explained reward for rational risk-bearing. It remains, even among economists, a genuinely unresolved anomaly.

## Country Risk Premium: The Add-On for Markets Like Korea

Everything above is typically estimated against a mature benchmark market like the United States. When valuing a market like Korea, practitioners commonly add a **country risk premium (CRP)** on top. One standard approach starts from a sovereign default spread derived from the country's credit rating (or its CDS spread), adjusts it upward to reflect that equities are usually more volatile than that country's bond market, and adds the result to the base, mature-market premium — roughly: Korea's equity risk premium = base (mature-market) premium + Korea's country risk premium. One distinction is worth being precise about: this country risk premium captures macro-level risk — sovereign default or instability — and is a conceptually different thing from the corporate-governance-driven discount discussed in [the Korea discount lesson](/en/basics/korea-discount-value-up-program/), where weak shareholder returns and minority-shareholder protections are the drivers. In practice, Korea's rating-based country risk premium tends to come out fairly modest, reflecting the country's solid sovereign credit rating — yet the Korea discount persists as a well-documented, separate phenomenon. That gap is itself informative: it suggests a discount factor that macro-level sovereign risk alone doesn't capture. When sizing up valuations in emerging or middle-income markets, it's worth keeping these two discount sources — macro country risk and firm-level governance discount — mentally separate rather than lumping them into one number.

## A Worked Example: How Much One Assumption Can Move Fair Value

Here's a simplified illustration of how much a single ERP assumption can swing a valuation. Assume a company with a risk-free rate of 3%, a beta of 1.0, and a perpetual annual equity cash flow of ₩10 billion with 0% growth. Cost of equity follows the CAPM formula — risk-free rate plus beta times ERP — and fair equity value under a simple perpetuity model is just the annual cash flow divided by the cost of equity.

| ERP assumption | Cost of equity | Implied fair value |
|---|---|---|
| 4% (low end of historical range) | 3% + 1.0 × 4% = 7% | ₩10B ÷ 7% ≈ ₩142.9B |
| 5.5% (midpoint) | 3% + 1.0 × 5.5% = 8.5% | ₩10B ÷ 8.5% ≈ ₩117.6B |
| 7% (high end of historical range) | 3% + 1.0 × 7% = 10% | ₩10B ÷ 10% = ₩100B |

Same company, same cash-flow forecast — yet moving the ERP assumption from 4% to 7% alone shifts the implied fair value from roughly ₩142.9 billion down to ₩100 billion, a swing of more than 30%. The point isn't that any one of these numbers is correct; it's that checking which ERP assumption underlies a valuation model matters just as much as understanding the discount-rate formula itself.

## Key Takeaways

- The equity risk premium is the extra return equity investors demand over the risk-free rate, and it's a direct input into CAPM's expected return and the cost of equity used in DCF/WACC discount rates.
- The historical approach averages decades of realized excess returns — a backward-looking method highly sensitive to benchmark choice, averaging method, and sample period.
- The implied approach solves backward from today's index price and expected cash flows — a forward-looking method that reads low when markets are hot and high when fear spikes.
- The Mehra-Prescott equity premium puzzle shows that historically observed stock-market excess returns are larger than standard consumption-based models can explain, and the gap remains unresolved decades later.
- Markets like Korea are typically valued using a base premium plus a country risk premium, but that macro add-on is conceptually distinct from the governance-driven Korea discount — the two shouldn't be conflated.

## FAQ

### What exact number should I use for the equity risk premium?
There's no single correct answer. Both the historical and implied methods have their own logic and limitations, and even within one method, the result shifts with the benchmark period or calculation approach used. What matters isn't memorizing a number — it's understanding which method produced it and how sensitive the resulting valuation is to that one assumption.

### If the implied premium is much lower than the historical average, does that mean the market is overvalued?
It's a reasonable hypothesis, but not a certainty. A low implied premium means today's price reflects either a more optimistic cash-flow outlook than the historical average assumed, or a lower required return. Whether that reflects genuine overexuberance or a legitimately lower risk perception requires further judgment — it isn't something the number alone can settle.

### If a country's risk premium is low, does that mean its stock market is safe?
No. The country risk premium is just an add-on derived from macro indicators like sovereign credit ratings or bond spreads — it doesn't capture other valuation-relevant factors like corporate governance, minority shareholder protections, or market liquidity. The persistence of the Korea discount, despite a relatively modest macro-level country risk premium, is a clear illustration of that gap.

> ⚠️ This lesson is for educational purposes only and does not constitute investment advice regarding any specific stock or market. Figures cited are illustrative reference ranges and examples; actual estimates vary by methodology and point in time.
