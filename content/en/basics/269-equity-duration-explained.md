---
slug: equity-duration-explained
title: "What Is Equity Duration? — Putting a Number on Why Growth Stocks Are So Rate-Sensitive"
description: "Equity duration turns the familiar claim 'growth stocks are more rate-sensitive' into an actual number, using the Gordon growth model, its link to the P/E ratio, and why real stock prices move less than the formula predicts."
order: 269
updated: 2026-12-17
keywords: ["what is equity duration", "stock duration explained", "why are growth stocks more interest rate sensitive", "equity duration formula", "Gordon growth model duration", "PE ratio and interest rate sensitivity", "growth vs value stocks rate sensitivity"]
seo_audited: 2026-12-17
---

## Two "Growth Stocks" — Same Label, Very Different Reaction to Rates

The lesson on [how interest rates affect stock valuations](/en/basics/interest-rates-and-stock-valuations/) covered the basic idea that growth stocks react more to rate changes than value stocks, using the bond-market concept of duration as a loose analogy: a long-maturity bond swings harder on a rate move than a short-maturity one, and a stock whose earnings sit mostly in the distant future behaves the same way. But that raises an obvious follow-up. Not all "growth stocks" are equally growth-y — so how much more sensitive is one versus another? Answering that requires turning the analogy into an actual calculation. That calculation is called **equity duration**, and this lesson walks through where the formula comes from, what it tells you, and — just as importantly — where it breaks down against real market behavior.

## Turning the Analogy Into a Formula: The Gordon Growth Model

The simplest valuation model that assumes cash flows grow forever at a constant rate is a special case of the logic covered in [discounted cash flow (DCF)](/en/basics/discounted-cash-flow-dcf/): the Gordon growth model. It prices a stock as P = D₁ ÷ (r − g), where D₁ is next year's dividend (or free cash flow), r is the discount rate, and g is the perpetual growth rate — just three variables. Applying the bond-market definition of duration (the present-value-weighted average timing of cash flows) to this growing perpetuity yields a well-known approximation: **duration ≈ (1 + r) ÷ (r − g)**. This framework traces back to bond strategist Martin Leibowitz, who formalized it as "growth duration" in the late 1980s; it later made its way into CFA curricula and finance textbooks as a standard way to quantify why growth and value stocks diverge under rate moves. You don't need to memorize the derivation — the one thing worth internalizing is this: **as the denominator (r − g) approaches zero, meaning the market's expected growth rate g creeps closer to the discount rate r, duration doesn't rise gently. It explodes.**

## Making the Explosion Concrete

Imagine three hypothetical companies, all discounted at the same 8% required return (r = 8%). Company A is a mature, value-like business with a 2% perpetual growth rate. Plugging in: duration ≈ 1.08 ÷ (0.08 − 0.02) = 1.08 ÷ 0.06 ≈ 18. Company B is a clear growth story with g = 6%: duration ≈ 1.08 ÷ (0.08 − 0.06) = 1.08 ÷ 0.02 ≈ 54 — roughly three times longer. Company C is an ultra-growth name the market is pricing as if it will grow at nearly the discount rate itself indefinitely, say g = 7%: duration ≈ 1.08 ÷ (0.08 − 0.07) = 1.08 ÷ 0.01 ≈ 108. Notice what happened: going from 2% to 6% growth (a 4-point jump) roughly tripled duration, but going from 6% to just 7% (a single extra point) doubled it again. That nonlinearity is the whole point. It isn't simply "growth stocks are more sensitive" — it's that **how close the market's implied growth assumption sits to the discount rate** determines the real sensitivity. An unprofitable company priced on the assumption that it will keep growing almost as fast as the market's own required return, indefinitely, carries a vastly longer and sharper duration than another stock that merely wears the same "growth" label.

## A Shortcut: P/E and Dividend Yield as Duration Proxies

Estimating r and g separately for every stock is impractical. In practice, the [valuation multiples](/en/basics/valuation-multiples-per-pbr-psr/) covered earlier — P/E and dividend yield — serve as rough stand-ins for duration. For a mature company with growth near zero, the formula collapses to roughly "1 ÷ required return," and if that required return tracks the dividend yield closely, duration ends up close to the inverse of the dividend yield — or, for a company paying out most of its earnings, something in the neighborhood of its P/E ratio. Flip that around: a stock trading at 40x or 50x earnings is implicitly telling you the market has priced in a lot of distant cash flow, so without separately estimating r and g, you can infer its duration is long simply from the multiple itself. A familiar number like the P/E ratio turns out to carry compressed information about a company's interest-rate sensitivity.

## Debt Stretches Duration Too

Distant cash flows aren't the only thing that lengthens duration. Heavily indebted companies carry structurally longer equity duration as well. As covered in the lesson on the [Merton model](/en/basics/merton-model-equity-as-call-option/), if you treat equity as a call option on the firm's total assets, more debt means more leverage embedded in that option — so a given change in the value of the underlying business, driven by rates, gets amplified in the equity's value. When a large share of earnings is tied up servicing interest that itself moves with rates, this financial-leverage effect stacks on top of the pure cash-flow-timing effect. An unprofitable, high-growth company that's also carrying significant debt doesn't get these two effects to offset — they compound, pushing rate sensitivity even higher.

## Why Real Prices Don't Move as Violently as the Formula Suggests

Here's the twist. Taking that duration-108 figure at face value implies a 1-percentage-point rate increase should wipe out close to 100% of the stock's value. High-growth, high-multiple names did get hit unusually hard during sharp rate-hiking cycles — but nothing close to a near-total wipeout from a single point of rate movement actually happened. Researchers associated with the CFA Institute have flagged exactly this gap for decades. The Gordon-model duration formula is blind to *why* rates are rising. One of the most common real-world reasons is inflation — and inflation doesn't just push up the discount rate; it tends to push up a company's nominal revenue and earnings too. So it isn't just the denominator (r) growing — the numerator (future cash flows) often grows in tandem, which cushions the actual price decline well below what the bare formula implies. This is exactly why the lesson on [breakeven inflation](/en/basics/breakeven-inflation-tips-explained/) draws a distinction between a nominal rate increase driven by rising real rates versus one driven by rising inflation expectations: rising real rates tend to hurt equities far more, while inflation-driven nominal rate increases are partly offset because nominal cash flows rise along with them — a pattern that shows up repeatedly in empirical studies.

## The Market Also Keeps Rewriting Its Growth Assumption

Another limitation: the formula treats g as a fixed number, but real markets don't. When rates rise alongside a slowing economy, growth expectations often get marked down at the same time, so numerator and denominator move together instead of r moving in isolation. Conversely, rates can rise even as a sector's growth narrative strengthens, in which case rising growth expectations partially offset the higher discount rate. The formula models r and g as independent variables, but in practice they're frequently correlated outputs of the same macro environment. This explains why the *direction* of the prediction — longer-duration stocks react more — holds up repeatedly in practice, while using the formula to forecast a precise magnitude of price decline is much less reliable. Equity duration is a tool for understanding direction and relative sensitivity, not a calculator for next month's drawdown.

## Duration Is a Straight Line; the Real Curve Isn't

Anyone who has studied bonds will recognize the term "convexity." Duration approximates the relationship between rates and price as a straight line, when the real relationship is curved. The same is true for stocks. The duration-108 figure above is only a linear approximation valid for a small rate move; for a large move, actual price behavior drifts further and further from that straight line. Worse, in the region where (r − g) is near zero, the curvature itself becomes extreme, so leaning on a single duration number to linearly translate "rates up 1 point" into "price down X%" is flawed by construction, not just by omission. Keeping this in mind makes clear that the gap between theory and reality discussed above isn't only about missing variables like inflation pass-through — it's also baked into the linear-approximation nature of duration itself.

## How This Gets Used at the Portfolio Level

In practice, investors rarely try to pin down the exact duration of a single stock. More commonly, the concept is used to gauge a *portfolio's* overall exposure to rates. Scanning a portfolio's holdings for P/E levels, dividend yields, and growth narratives gives a rough sense of how rate-sensitive the whole book is leaning. A portfolio heavy in long-duration names (high P/E, low yield, high debt, growth-dependent) can swing sharply on a single rate announcement, while one weighted toward short-duration names (low P/E, high yield, low debt, value-oriented) tends to be more cushioned. This isn't a signal to bet on a rate direction — it's a risk-management lens for recognizing how concentrated a portfolio already is in exposure to a single macro variable.

## Key Takeaways

- Beyond the qualitative claim that growth stocks are more rate-sensitive, the Gordon-model-derived approximation "duration ≈ (1+r)/(r−g)" turns that sensitivity into an actual number.
- As the denominator (r − g) approaches zero, duration rises nonlinearly — not gently — so what really drives sensitivity is how close the market's implied growth rate sits to the discount rate, not the "growth stock" label alone.
- High P/E, low-yield stocks, and companies carrying significant debt, structurally carry longer equity duration.
- The formula ignores why rates are rising (inflation versus real rates) and treats growth expectations as fixed, so real-world price sensitivity tends to be milder than the theoretical number suggests.
- The most realistic use of equity duration isn't predicting a single stock's exact move — it's a risk-management lens for understanding how structurally exposed a portfolio is to interest-rate risk.

## FAQ

### Is holding a long-duration stock automatically bad?
No. Duration describes the direction and magnitude of a risk, not whether it's good or bad. When rates are falling, long-duration stocks tend to rebound more sharply for the same reason they fall harder when rates rise. What matters is being aware of how — and how much — your portfolio is exposed to rate moves.

### Can this formula predict how much a stock will drop on a specific rate announcement?
Not reliably. As covered above, the formula treats growth and the discount rate as fixed, independent inputs, but in reality both the reason rates are moving (inflation versus real rates) and growth expectations themselves shift together. Equity duration is useful for comparing relative sensitivity across stocks, not for calculating a precise expected price move.

### Is a value stock's duration basically zero?
No. A low growth rate doesn't make duration zero — even with g at 0%, the formula still leaves duration at roughly "1 ÷ discount rate," so value stocks remain rate-sensitive too. The accurate way to think about it is that their sensitivity is much smaller and more gradual than a growth stock's, not that it's absent.

> ⚠️ This article is for informational and educational purposes only and does not constitute investment advice. The figures used are simplified hypothetical examples meant to illustrate the underlying mechanism, not data about any real company or market. All investment decisions and their outcomes are the sole responsibility of the individual investor.
