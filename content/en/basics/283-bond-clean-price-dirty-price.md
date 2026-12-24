---
slug: bond-clean-price-dirty-price
title: "Clean Price vs. Dirty Price in Bonds — Why the Same Bond Has Two Prices"
description: "Why the quoted clean price of a bond and the dirty price you actually settle at differ, how accrued interest creates that gap, and how day count conventions and taxes fit in."
order: 283
updated: 2026-12-24
keywords: ["clean price vs dirty price", "what is accrued interest bond", "bond accrued interest calculation", "why does bond settlement amount differ from quote", "day count convention explained", "bond interest withholding tax", "clean price definition"]
seo_audited: 2026-12-24
---

## The Price on Screen Isn't What You Actually Pay

Anyone who has traded over-the-counter bonds through a brokerage app has probably hit this moment: you place an order at the quoted price, but when the trade confirmation comes through, the amount actually settled is slightly higher than the number you saw on screen. That isn't a glitch. Bonds are quoted in **two different prices** by design, and it's entirely normal for the quote you see and the amount that changes hands to differ. [Bond duration and convexity](/en/basics/bond-duration-and-convexity/) covered why and how much a bond's price moves when rates change; this lesson covers why the price itself splits into two numbers in the first place, and where that gap comes from.

## Clean Price and Dirty Price — The Quote Without Interest, and the Quote With It

A bond pays interest (a coupon) on fixed dates throughout its life. But bonds don't only trade on those coupon dates — they can be bought and sold on any day in between. That's where the complication starts. If you buy a bond sometime after the last coupon payment but before the next one, you'll hold it until the next coupon date and then receive the full coupon payment in one lump sum. But that payment includes interest that accrued during a stretch of time you didn't actually hold the bond — the stretch the seller held it. This interest that has built up since the last coupon payment but hasn't yet been paid out is called **accrued interest**.

If the buyer didn't compensate the seller for this, the buyer would effectively pocket the seller's share of interest for free when the next coupon arrives. So market convention settled on having the buyer pay the seller that accrued amount on top of the quoted price at the time of the trade. The quoted price that excludes accrued interest is the **clean price**; the full amount actually settled, which adds accrued interest to that, is the **dirty price**. The relationship is simple:

```
Dirty price = Clean price + Accrued interest
```

## Why Split the Price at All

Quoting bonds at the clean price lets investors see the bond's own value movement separately from its coupon schedule. If you only looked at the dirty price, it would show a sawtooth pattern — dropping sharply every time a coupon is paid and accrued interest resets to zero — even though nothing about the bond's actual value changed; interest was simply paid out and the accrual clock restarted. [Ex-dividend date](/en/basics/ex-dividend-date-explained/) covers the same underlying mechanism for stocks: the price drops by exactly the amount of the dividend paid. The dirty price dropping on each coupon date works the same way. The clean price, by stripping out that interest-payment effect, reflects only economic factors — changes in market yields or the issuer's credit quality — and so moves far more smoothly over time. That's why when investors compare whether "this bond's price went up or down," they're almost always looking at the clean price, while the dirty price (and the accrued interest buried inside it) matters only for actual settlement and tax calculations. Conventions also differ somewhat by market: exchange-listed bonds are typically quoted clean, while some over-the-counter markets quote dirty directly, so it's worth checking which convention a given trading screen is using.

## A Numeric Example

Consider a bond with 1,000,000 won face value and a 4% annual coupon paid semiannually (20,000 won per payment). Say 91 days have passed since the last coupon date, and the bond's clean price is currently quoted at 980,000 won. Accrued interest works out roughly as follows. (This is a simplified example to illustrate the mechanism — the exact formula used in practice depends on the bond's specified day count convention.)

```
Accrued interest ≈ Face value × Coupon rate × (Days elapsed ÷ 365)
                 = 1,000,000 won × 4% × (91 ÷ 365)
                 ≈ 9,973 won
```

The dirty price the buyer actually settles at is **980,000 + 9,973 ≈ 989,973 won**. The screen shows a clean price of 980,000 won, but roughly 10,000 won more actually leaves the buyer's account. On the coupon payment date itself, accrued interest is zero, so clean and dirty price coincide; the moment the coupon is paid, accrued interest starts building again from zero.

## The Rulebook Behind the Number: Day Count Conventions

The example above used the simplest possible approach — dividing elapsed days by 365 — but real bond markets apply different rules for "how many days is a year" and "how do you count elapsed days," depending on the bond. This rulebook is called a **day count convention**. Some use actual calendar days (Actual/365 or Actual/Actual), while others assume every month has exactly 30 days and every year has 360 (the 30/360 convention). The same bond held for the same period can produce a slightly different accrued-interest figure depending on which convention applies. Government bonds, corporate bonds, and different national markets have each settled on their own conventions, so institutional traders settling an over-the-counter bond trade check the issue's specified day count convention first. Individual investors rarely need to calculate this by hand, but knowing that a fixed rulebook sits behind the accrued-interest figure on a brokerage screen is enough to resolve the occasional "why is this number slightly different from what I expected."

One exception is worth remembering. A **zero-coupon bond**, covered in [bond duration and convexity](/en/basics/bond-duration-and-convexity/), pays no interim coupon at all, so there's no such thing as accrued interest regardless of when it trades — clean price and dirty price are identical for a zero-coupon bond. The clean/dirty distinction only has meaning for ordinary coupon-paying bonds.

## Bond ETFs Can Create the Same Confusion

Investors who hold only bond ETFs, and never trade an individual bond directly, benefit from understanding this too. As the bonds inside an ETF accrue interest daily and that interest gets paid out and reset on distribution dates, the ETF's NAV or iNAV (indicative net asset value) on a brokerage screen can appear to step down around ex-distribution dates. That's not the ETF itself suddenly losing value — it's the same accrued-interest reset mechanism showing up at the fund level as distributions are paid. Understanding the clean/dirty price structure at the individual-bond level makes it easier to recognize this as a normal pattern tied to interest payments, rather than mistaking it for impairment. This effect shows up more often in monthly-distribution bond ETFs, since the reset happens more frequently — if a NAV chart looks like it keeps drifting down in small steps, checking the distribution schedule first is the right move before assuming something is wrong.

## Why This Distinction Matters for Bond Investing Generally

The clean/dirty price split is more than a vocabulary note — it's part of the basic grammar for reading bond prices. When news or a brokerage report says "bond prices rose" or "yields fell," the number behind that statement is almost always the clean price. But the moment money actually leaves an account, or a tax authority calculates a taxable amount, the dirty price — and the accrued interest inside it — becomes the relevant figure. Missing this distinction makes it easy to mistake a quoted-price change and a settlement amount for an error when they're simply answering different questions. An investor who buys a bond at issuance and holds to maturity without ever trading it mid-cycle will rarely encounter this distinction at all, since no accrued interest ever builds up to settle. But for anyone actively trading over-the-counter bonds, or reviewing a bond-wrap or trust product's statements line by line, knowing how these two prices relate makes it that much easier to read a price quote correctly.

## Key Takeaways

- A bond can trade on any day between coupon dates, and the unpaid interest that has accumulated since the last coupon payment is called accrued interest.
- The clean price is the quoted price excluding accrued interest; the dirty price adds accrued interest on top and is the full amount actually settled. Dirty price = Clean price + Accrued interest.
- The clean price strips out the effect of coupon payments and reflects the bond's underlying value, so it's used for comparing price trends; the dirty price is what matters for actual settlement and tax calculations.
- Day count conventions (Actual/365, Actual/Actual, 30/360) determine exactly how accrued interest is calculated, and they differ by bond type and market.
- A bond ETF's NAV or iNAV can appear to step down around distribution dates — this is the same accrued-interest reset mechanism playing out at the fund level, not a sign of impairment.

## FAQ

### Which price is the "real" price of a bond — clean or dirty?
Both are prices for the same bond; they just serve different purposes. Use the clean price to compare trends and assess value, and the dirty price to see what actually changes hands. Neither is more "real" than the other — they answer different questions.

### If I buy a bond exactly on its coupon payment date, do I avoid paying accrued interest?
Yes. Accrued interest builds up from the last coupon date to the trade date, so on the coupon payment date itself it's zero, and clean and dirty price are identical. Starting the next day, accrued interest begins accumulating again from zero.

### Does the buyer or the seller bear the tax on accrued interest?
Since it represents interest earned during the seller's holding period, it's generally treated as income attributable to the seller for tax purposes. That said, the exact withholding mechanics can vary by trading channel (brokerage desk, OTC trade, etc.) and jurisdiction, so checking with your broker on the specifics is the reliable way to confirm this for any given trade.

> ⚠️ This article is for informational purposes only and does not constitute investment or tax advice. The numeric example is a simplified hypothetical used to explain the concept; actual accrued-interest calculations, tax rates, and withholding rules vary by bond type, trading channel, and jurisdiction, and can change with regulation. Always confirm specifics with your broker or a tax professional before trading or filing. Investment decisions and their outcomes are the sole responsibility of the investor.
