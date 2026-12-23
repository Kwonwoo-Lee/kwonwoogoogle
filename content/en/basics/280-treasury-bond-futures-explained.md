---
slug: treasury-bond-futures-explained
title: "Treasury Bond Futures Explained — Why They Settle in Cash Against a Bond That Doesn't Exist"
description: "Why Treasury bond futures track a hypothetical notional bond instead of an actual issued one, settle entirely in cash, and why the 3-year and 10-year contracts react so differently to rate moves."
order: 280
updated: 2026-12-23
keywords: ["what are treasury bond futures", "treasury futures cash settlement explained", "3 year vs 10 year treasury futures difference", "how treasury futures track interest rates", "treasury futures hedging explained", "notional bond futures contract"]
seo_audited: 2026-12-23
---

## The Headline "Foreigners Sold 150,000 Treasury Futures Contracts" — What Is Actually Being Traded?

Financial news often reports that "foreign investors heavily sold 3-year Treasury futures" or that "the 10-year Treasury futures contract plunged as the yield curve steepened." At first glance this sounds like ordinary bond trading, but the instrument behind these headlines is **Treasury bond futures**, a derivative — not the bonds themselves. [Stock index futures](/en/basics/stock-index-futures-basis-explained/) use a real, tradable index like KOSPI 200 as their underlying asset. Treasury bond futures take this one step further into unusual territory: the "bond" they track doesn't actually exist anywhere in the market. It's a notional construct the exchange invented. This lesson walks through why the contract is built this way, how its price connects to interest rates, and why a 3-year contract and a 10-year contract — both labeled "Treasury futures" — behave so differently from each other.

## What Treasury Futures Actually Are — Tracking a Bond That Was Never Issued

Treasury bond futures are exchange-traded derivatives priced off government bond yields, and in Korea they trade in 3-year, 5-year, 10-year, and 30-year maturities on the Korea Exchange (KRX). The crucial detail is that the "underlying bond" referenced in the contract specification isn't any specific bond the government has actually issued. Instead, the contract defines a **hypothetical notional bond — a 5% coupon, semiannual-pay bond that exists only on paper**, often called the "standard bond" (표준물). The reason for this design is straightforward. Actual government bonds in the market carry a patchwork of different maturities and coupon rates, and they're constantly being issued or retired as they mature. If a futures contract were pinned to one specific real bond, that bond could become scarce or illiquid at any point, and its price — and therefore the futures price — could become distorted by nothing more than a supply squeeze in that one issue. Anchoring the contract to a fixed, hypothetical bond instead keeps the relationship between the futures price and the overall level of interest rates consistent no matter which actual bonds are circulating in the market at any given time. This notional-bond design is unique to bond futures and stands in clear contrast to equity index futures, which simply track a real, observable index.

## No Bonds Change Hands at Expiration — How Cash Settlement Works

A natural question follows: if the underlying bond doesn't exist, what gets exchanged when the contract expires? The answer is **nothing physical changes hands at all**. Treasury futures settle entirely in cash — the difference between the final settlement price and the price at which a position was opened is paid or received in cash, with no bond delivery involved. But the final settlement price itself isn't an arbitrary number. Each expiration month, the exchange assembles a **basket of actual issued government bonds** whose remaining maturities are close to the notional bond's, and calculates the settlement price by taking a volume-weighted average of those real bonds' actual market yields and working backward to a price. In other words, the "ruler" used to measure value — the notional bond — stays fixed, but what that ruler measures is pulled fresh every day from real, currently trading bonds. That combination lets the futures price track genuine market interest rates closely while staying largely insulated from supply-and-demand quirks affecting any single bond issue.

> By comparison, U.S. Treasury futures work differently: the seller must physically deliver an actual bond from an eligible list, and the bond that's cheapest for the seller to deliver is called the "cheapest-to-deliver" bond. Korea's Treasury futures skip physical delivery entirely and settle in cash from the start — a fundamentally different design philosophy.

## Price and Yield Move in Opposite Directions — A Numeric Example

The single most important thing to internalize about Treasury futures is that **price and yield move in opposite directions**. This is the same price-yield relationship covered in [bond duration and convexity](/en/basics/bond-duration-and-convexity/) applied to a futures contract: a bond's price is the present value of its future interest and principal payments, so when the discount rate — market yield — rises, price falls, and vice versa. Take a numeric example: assume a 10-year Treasury futures contract is priced at 106.00 with a duration of roughly 8 years. If the market yield rises by 0.1 percentage points (10 basis points), the price moves approximately as follows:

**Price change ≈ −Duration × Yield change = −8 × 0.001 = −0.8%**

106.00 × 0.008 ≈ a **0.85-point** drop, moving the futures price to roughly 105.15. A 10bp decline in yield would move it up to roughly 106.85 by the same logic. So when a headline says "Treasury futures plunged," that almost always means market yields spiked, and "Treasury futures surged" can be read directly as "yields fell."

## Why 3-Year and 10-Year Contracts Feel So Different

The same instrument category behaves very differently depending on maturity, and the key variable is **duration** — sensitivity of price to a given change in yield. The 3-year contract has shorter duration, so it moves less for the same-sized yield change, but it tends to react more directly to near-term central bank policy decisions and short-term rate expectations. The 10-year contract has much longer duration, so the same yield move produces a far bigger price swing, and it tends to reflect longer-horizon expectations about growth and inflation rather than the current policy rate. The spread between short and long yields covered in [yield curve inversion](/en/basics/yield-curve-inversion/) is exactly this dynamic playing out — the two maturities responding to different drivers, causing the gap between them to widen or narrow. Professional traders sometimes combine 3-year and 10-year contracts in a fixed ratio to bet purely on that spread rather than on the level of rates, but this kind of curve trade demands considerable rate expertise and position management skill.

## Who Trades Treasury Futures, and Why

The dominant participants in the Treasury futures market are institutions — insurers, banks, and asset managers — and foreign investors account for a notably large share of trading volume. The most common reason institutions use this instrument is **hedging**. A life insurer, for example, carries liabilities that won't come due for decades, and when interest rates fall sharply, the present value of those future obligations rises, widening the gap between assets and liabilities. Rather than selling and rebuying actual bonds, the insurer can take a long position in 10-year Treasury futures: if rates fall, a gain on the futures position offsets the growing liability burden, without ever touching the underlying bond holdings. This is the same "reduce risk without closing the position" logic covered in [risk management basics](/en/basics/risk-management-basics/), applied through a derivative. Plenty of trading is also purely directional — betting on where rates are headed rather than hedging anything — and because Treasury futures trade on margin, the leverage effect described in [margin trading](/en/basics/margin-trading-leverage/) is built into the structure, meaning a wrong-way bet can produce losses well beyond the margin posted in a short period.

## What Individual Investors Should Keep in Mind

Treasury futures are technically open to individual investors, but they're not an easy instrument to handle in practice. First, contract sizes and margin requirements are large, making it hard to scale into a position gradually. Second, while interest rate moves look small compared to stock price swings, duration amplifies those moves the way leverage does, so it's common to see a large futures P&L result from a yield change of only a few basis points. Third, a Treasury futures position doesn't move in perfect lockstep with any actual bond an investor might hold — when the notional bond's maturity and coupon don't exactly match the real bond being hedged, a residual **basis risk** remains, related to the liquidity and funding-cost dynamics also covered in [the repo market](/en/basics/repo-market-explained/). For most individual investors, the more practical use of Treasury futures isn't trading them directly — it's reading their price moves in the news as a signal of which direction market interest rates are currently heading.

## Key Takeaways

- Treasury bond futures track a hypothetical notional bond — not any specific real bond issued by the government — and settle entirely in cash rather than through physical delivery.
- The final settlement price is calculated from a basket of actual government bonds' market yields, so while the notional benchmark stays fixed, real market rates feed into the price every day.
- Like regular bonds, futures prices move opposite to yields, and the longer the duration (the longer the maturity), the larger the price swing for the same yield change.
- The 3-year contract reacts more to near-term policy rate expectations, while the 10-year contract reflects longer-term growth and inflation expectations — watching both together helps gauge what the market expects for the rate path.
- Institutions mainly use Treasury futures for hedging interest rate risk and for directional bets, but the leverage built into margin trading makes them a high barrier-to-entry instrument for individual investors.

## FAQ

### If I buy Treasury futures, do I actually end up owning government bonds?
No. Treasury futures settle only in cash at expiration — no physical bond changes hands. To actually hold government bonds, you'd need to buy the bonds themselves or a Treasury bond ETF instead of the futures contract.

### Does a rising Treasury futures price mean interest rates are rising?
The opposite. Bond prices and yields move in opposite directions, so a rising futures price means market yields are falling, and a falling futures price means yields are rising.

### Which is riskier — the 3-year or the 10-year Treasury futures contract?
Generally, the 10-year contract has longer duration and reacts more sharply to the same-sized yield change, so its price swings tend to be larger. That said, which position is "riskier" in practice also depends heavily on the size and leverage of the trade itself.

> ⚠️ This article is for informational purposes only and is not investment advice. The numeric example here is a simplified hypothetical used to explain the concept; actual contract specifications and settlement procedures are set by the relevant exchange and can change, so always verify the latest official terms before trading. Investment decisions and their outcomes are the sole responsibility of the investor.
