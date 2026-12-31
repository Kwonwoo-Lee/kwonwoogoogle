---
slug: tokenized-stock-premium-discount
title: "Tokenized Stock Premium and Discount: Trading the Weekend Gap Between Token and Underlying Price"
description: "Why tokenized stocks like xStocks and Korean stock-tracking tokens trade at a premium or discount to the underlying, and why that gap is harder to arbitrage than it looks."
order: 161
updated: 2026-12-31
keywords: ["tokenized stock premium discount", "tokenized stocks explained", "xStocks premium arbitrage", "weekend stock token trading", "tokenized stock risk", "stock tokens price gap", "24/7 stock trading arbitrage", "tokenized equity NAV"]
seo_audited: 2026-12-31
---

## The Market Is Closed. The Token Isn't.

On the morning of July 27, 2026, Samsung Electronics closed the regular session at 183,700 won. At the same moment, a tokenized product tracking Samsung Electronics was trading at 179,419 won — a gap of about 2.33%, with the token sitting below the last printed price of the actual stock. SK Hynix and Hyundai Motor tokens showed the same pattern that morning, all trading at a discount, and the average gap across the three names was about 1.41%. This is **tokenized stock premium/discount**: because these blockchain-based products keep trading when the underlying exchange is closed, a gap between the two prices can open up and simply sit there until the regular market reopens. This lesson covers why that gap forms, how some traders read it as a signal, and why "there's a gap, so there's an arbitrage" turns out to be a lot less simple in practice.

## Two Very Different Products Share One Name

"Tokenized stock" actually covers two structurally different products, and the premium/discount means something different depending on which one you're looking at.

- **1:1 collateralized tokens (tokenized securities)**: products like xStocks or Robinhood's European stock tokens, where a custodian holds the real share or an ADR and issues a token on-chain that's meant to represent exactly one share's worth of value.
- **Perpetual-futures-style tokens (derivative products)**: offered by some crypto exchanges — Korean platforms running Samsung Electronics or SK Hynix "stock token" products are an example — where no real share is ever held. It's a cash-settled perpetual contract on the stock's price, and unlike the collateralized version, it can carry leverage.

| | Collateralized token | Perpetual-futures token |
|---|---|---|
| Backing | Custodian holds real shares/ADR | None — cash settlement only |
| Leverage | Usually none (1x) | Often several times leverage |
| Issuance/redemption | Only on underlying market's business days | No redemption mechanism at all |
| What the gap means | Premium/discount to NAV | A leveraged bet on the next open |
| Main risk | Custodian/counterparty risk, slow redemption | Liquidation risk |
| Examples | xStocks, Robinhood EU tokens | Korean exchange perpetual stock tokens |

Mixing these two up is the easiest way to misread what a given premium or discount is actually telling you.

## Why the Gap Forms: Two Markets, One Settlement Window

As covered in [ETF premium and discount trading](/en/strategies/etf-premium-discount-nav-arbitrage/) (Lesson 111), ETFs can also trade away from NAV, but authorized participants can create and redeem shares throughout the regular session, which closes the gap quickly. Tokenized stocks don't have that safety valve on the same schedule. The secondary market — the token exchange — can run 24 hours a day, seven days a week, but issuance and redemption through the issuer are only available on the underlying stock market's business days. During the hours the underlying market is closed, there's simply no creation/redemption mechanism pulling the token price back toward NAV.

During that window, the token price is set entirely by supply and demand inside the token venue itself, plus whatever signal traders extract from related assets or global indices that are still moving. Kaiko Research has found that a large share of tokenized-stock trading volume actually happens outside regular market hours, and that there is genuine weekend price discovery — but the price gap that opens up during closed hours remains, in their assessment, an unresolved structural issue. On top of that, liquidity on weekends and overnight is typically much thinner than on weekdays, so a single sizable order can move the price more than it would during the regular session, and bid-ask spreads tend to widen. This is fundamentally the same mechanism covered in [CME gap trading](/en/strategies/cme-gap-fill-trading/) (Lesson 160) for Bitcoin futures — the only difference is that "futures versus spot" is replaced by "token versus underlying share."

<figure class="diagram">
  <img src="/static/img/charts/en/tokenized-stock-premium-discount.svg" alt="Diagram showing the underlying stock's regular trading session versus its closed hours, with the token price continuing to move during the closed window and drifting into a premium or discount band relative to the last regular-session close, then converging back once the underlying market reopens on Monday" loading="lazy">
  <figcaption>While the underlying stock market is closed, the token keeps trading and can drift into a premium or discount against the last regular close. Because issuance and redemption only run on the underlying market's business days, nothing pulls the two prices back together until it reopens.</figcaption>
</figure>

## Reading the Gap as a Leading Indicator

Some analysts treat this gap less as a trade signal and more as a preview. One TigerResearch analysis found that when SK Hynix's perpetual-futures token rose after the regular Korean market closed, the underlying stock opened higher the next session 95% of the time; when the token fell, the underlying opened lower 78% of the time. A separate analysis from iM Securities described the token market as functioning like an overnight price-discovery venue that reflects post-close information, rather than something that directly drives the underlying's own order flow.

That said, these are figures from **one analysis firm, over one specific sample window, for specific tickers** — not a rule verified across every stock and every period. Leveraged products also tend to exaggerate moves relative to the underlying, which can inflate the apparent signal. Treat this as a rule of thumb worth layering alongside news and macro context, not a mechanical "token up, buy tomorrow" trigger.

## Why Arbitrage Is Harder Than It Looks

Seeing a gap naturally suggests selling the token and buying the share, or vice versa. For collateralized tokens, that's directionally correct in theory — but it runs into three practical walls.

1. **The redemption window is closed exactly when the gap is biggest.** The gap tends to be largest while the underlying market is shut, which is precisely when there's no way to convert the token into the real share (or back) to lock in the difference.
2. **You need accounts and capital straddling two worlds.** Capturing the spread means holding both a token-exchange account and a traditional brokerage account, with capital tied up in both until the gap closes — often meaning you're exposed to further weekend news before Monday's open.
3. **Fees and spreads eat into the headline number.** A reported 2% gap sounds attractive, but if the round-trip bid-ask spread and both platforms' fees add up to 1.5%, the actual captured edge is closer to 0.5%. Chasing the gap number itself, without netting out costs, is a common way to end up paying fees for nothing.

Perpetual-futures tokens don't even fit this framework. With no redemption mechanism, there's no NAV to converge toward — it's a leveraged directional bet on which way the underlying will move when the regular market reopens, not an arbitrage. A handful of platforms, including Ondo starting in June 2026, have begun offering weekend minting and redemption for select assets specifically to narrow this gap, but as of now that remains the exception rather than the norm.

## A Worked Example

Take a simplified version of the Samsung Electronics case above. Say Friday's regular close is 184,000 won, and by Saturday night the token has drifted to 180,320 won — a 2% discount. A trader who buys the token at that discount and plans to short the underlying share the instant Monday's market opens is, in theory, capturing that 2% gap. In practice, though, (1) the token's bid-ask spread costs roughly 0.3%, (2) the token exchange's trading fee costs roughly 0.2%, and (3) shorting the underlying share brings its own borrow costs and margin requirements. Net those out and the real captured edge can easily fall well under 1% — and if fresh bad news hits before Monday's open and the underlying falls too, the trade can lose money outright. The number that matters isn't the headline gap; it's the gap minus costs minus the risk of further adverse moves before the position can close.

## Risks and Limits

- **Liquidation risk.** Leveraged perpetual-futures tokens can be force-liquidated if the gap moves against the position. SK Hynix's token product reportedly fell nearly 15% in a single day under this 24/7 structure, prompting commentary that round-the-clock trading makes this kind of move scarier, not safer.
- **Custodian and platform risk.** Whether a collateralized token is genuinely backed 1:1 depends entirely on the custodian and issuer's integrity. Reports surfaced of exchanges canceling a tokenized offering tied to a 2026 IPO and refunding customer orders shortly after launch — details vary by report, so treat it as a cautionary example of issuance risk rather than a settled fact.
- **No shareholder rights.** Token holders are generally not registered as shareholders of the underlying company, which typically rules out voting rights and other shareholder privileges.
- **Regulatory gray zone.** How perpetual-futures-style stock tokens are regulated varies by jurisdiction and platform, and investor protections may not match those of traditional stock markets.

## FAQ

### How is this different from ETF premium/discount?
The core mechanic is similar — price drifting away from a reference value and then converging — but ETFs have authorized participants creating and redeeming shares throughout the regular session, closing gaps quickly. Tokenized stocks can only create or redeem on the underlying market's business days, so a gap that opens during closed hours has no mechanism to close it until the market reopens.

### If the gap is large, is it automatically a free arbitrage?
No. Even with collateralized tokens, the redemption window is usually closed exactly when the gap is widest, and once spreads, fees, and (for the underlying leg) borrow costs are netted out, the real captured edge is often much smaller than the headline percentage — sometimes negative. Perpetual-futures tokens aren't arbitrage at all; they're a directional, leveraged bet.

### Which structure is safer — collateralized or perpetual-futures tokens?
It's hard to generalize, but collateralized tokens are structurally more conservative since they carry no leverage and are backed by a real asset, while perpetual-futures tokens carry leverage-driven liquidation risk as their central variable. That said, collateralized tokens still carry custodian and issuer risk, so "collateralized" shouldn't be read as "risk-free."

## Summary

- Tokenized stocks trade around the clock, but split into two structurally different products — 1:1 collateralized tokens and leveraged perpetual-futures tokens — and the premium/discount means something different for each.
- The gap exists because the secondary (token) market never stops trading while issuance and redemption only run on the underlying market's business days, leaving no mechanism to close the gap during closed hours.
- Some analysts use the overnight gap as a leading indicator for the next session's open, but that's based on specific firms' specific samples, not a verified universal rule.
- Arbitrage is harder than the headline gap suggests because the redemption window, dual-account capital requirements, and fees/spreads each eat into the real captured edge.
- Liquidation risk, custodian/platform risk, the absence of shareholder rights, and regulatory uncertainty are all real costs of this structure that need to be weighed before trading it.
