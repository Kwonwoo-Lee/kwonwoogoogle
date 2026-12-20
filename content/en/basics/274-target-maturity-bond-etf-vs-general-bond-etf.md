---
slug: target-maturity-bond-etf-vs-general-bond-etf
title: "Target-Maturity Bond ETFs vs. Regular Bond ETFs: Why One Expires"
description: "A regular bond ETF keeps its duration constant forever, while a target-maturity ETF's duration shrinks to zero and the fund delists — here's the structural reason why."
order: 274
updated: 2026-12-20
keywords: ["target maturity bond ETF explained", "defined maturity bond ETF", "bond ETF duration zero", "bond ETF vs individual bond", "why does a bond ETF delist", "iBonds ETF how it works", "bond ETF maturity date"]
seo_audited: 2026-12-20
---

## Why Do Some "Bond ETFs" Have a Maturity Date and Others Don't?

Once you understand [bond duration](/en/basics/bond-duration-and-convexity/), an obvious question follows: an individual bond returns your principal and disappears at maturity, so why does a bond ETF like TLT keep trading year after year with no end in sight? Then, scrolling through a broker's bond ETF list, you run into names like "iShares iBonds Dec 2027 Term Treasury ETF" or, in Korea, "KODEX 25-12" — funds that clearly carry a maturity date baked right into the name. These aren't the same product wearing different labels. They're built on opposite philosophies for handling one thing: duration. A regular bond ETF is engineered to hold its duration constant forever. A target-maturity (or "defined-maturity") ETF is engineered to let duration shrink toward zero and then terminate. Understanding that one design choice explains why two funds both called "bond ETFs" can behave in completely different ways as rates move.

## Regular Bond ETFs: Engineered to Keep Duration Constant Forever

A fund like TLT (20+ year U.S. Treasuries) or a typical long-duration bond ETF doesn't buy one basket of bonds and ride it to maturity. The manager sets a duration target — say, "average maturity 20+ years" — and continuously sells bonds that have aged out of that range while buying newly issued bonds that fit it. A bond that was "20+ years to maturity" when purchased eventually ages down to 19 years, gets sold, and is replaced by a freshly issued long bond. Because this rotation never stops, the fund's average duration stays roughly constant indefinitely, and the fund itself has no scheduled end date. The direct consequence: this ETF's interest rate sensitivity doesn't fade with how long you've held it. Hold it for ten years, and a 1-point move in rates still moves the price by roughly the same percentage it did on day one. In a sustained rising-rate environment, that means losses don't naturally heal over time — the fund is always "freshly exposed" to whatever rates do next.

## Target-Maturity ETFs: Engineered to Let Duration Shrink to Zero

A target-maturity ETF takes the opposite approach. In the U.S., BlackRock's iShares iBonds series popularized this structure; in Korea, several asset managers launched a wave of these funds simultaneously in November 2022, naming them things like "23-12" or "24-10" to spell out the exact year and month the fund terminates. The fund buys a basket of bonds that all mature around the same date and then simply holds them — no selling, no replacing. As the underlying bonds mature one by one and return principal and interest, that cash isn't reinvested; it accumulates until the fund's own termination date, at which point it's distributed to shareholders and the ETF delists. iShares describes the same mechanics for iBonds: holdings gradually shift into cash-equivalents in the months before the final maturity date, and once the last bond matures, the fund closes and pays out, much like an individual bond would. Because nothing gets swapped out along the way, duration shrinks naturally and mechanically. Going back to the definition from [bond duration](/en/basics/bond-duration-and-convexity/) — the present-value-weighted average time until remaining cash flows arrive — each passing coupon and maturity simply removes a cash flow from that average, so the average keeps shortening on its own. By the time the last bond repays principal, there are no remaining cash flows left to be sensitive to rates, so duration hits exactly zero. As that endpoint approaches, the fund behaves more and more like simply holding an individual bond to maturity.

## The Numbers: Same Rate Shock, Very Different Outcomes

The gap between the two structures widens the longer you hold. Compare a regular bond ETF and a target-maturity ETF that both start with a duration of 5, where the target-maturity fund terminates in five years.

| | Regular bond ETF (duration held at 5) | Target-maturity ETF (5-year maturity) |
|---|---|---|
| Duration at purchase | 5 | 5 |
| Duration after 3 years | ~5 (maintained by rotation) | ~2 (shrinks naturally) |
| Duration at termination | None — never terminates | 0 |
| Price impact of a +1pt rate shock, 3 years in | ~-5% (same shock as day one) | ~-2% (shock has shrunk) |
| Outcome if held to term | Continuously exposed to whatever rates do | Converges toward the yield-to-maturity (YTM) locked in at purchase |

Given the identical rate shock, the regular ETF swings by the same magnitude no matter how long you've owned it, while the target-maturity ETF's sensitivity keeps fading as its end date approaches. And if you hold a target-maturity ETF from purchase all the way to termination, the path rates took in between matters far less than it would for the regular fund — the outcome tends to converge toward the YTM you could see at the time you bought in. That's functionally close to what happens when you buy an individual bond and hold it to maturity yourself; the ETF wrapper just adds diversification across several issuers' bonds in one purchase and the ability to trade intraday, which a single bond doesn't offer as conveniently.

## Regular vs. Target-Maturity: Which One Fits Which Goal

The two structures aren't a better-or-worse comparison — they're built for different jobs. If your goal is to position for falling rates, or to use bonds as a portfolio-wide volatility lever that you can trade in and out of at will, a regular bond ETF with a maintained duration is the right tool: it captures the full upside if rates drop, and it never forces you into a fixed holding horizon. If instead you have a specific future date in mind — needing a lump sum in three to five years, for instance — and want something closer to a knowable outcome if held to term, a target-maturity ETF fits better. The pitch that made these funds popular in Korea from 2022 onward was exactly that combination: a deposit-like sense of "hold it and know roughly what you'll get," plus the extra possibility of capital gains that a plain savings deposit never offers. Net asset values in the category climbed quickly after the initial 2022 launches, and multiple managers kept rolling out new target-years and underlying asset types — government bonds, bank bonds, corporate bonds — in response to investor demand.

## The Trap: The "Just Like a Deposit" Comparison Only Goes So Far

Marketing materials for target-maturity ETFs often lean on the "feels like a deposit" framing, and it's worth treating that as a loose analogy rather than a literal description. First, these funds carry no deposit insurance and no principal guarantee — if an issuer inside the basket defaults or gets downgraded, the fund can take a real loss. Second, the "converges to the YTM you saw at purchase" story only holds if you actually hold to termination. Because it's a listed, tradable ETF, you can sell early — and an early sale happens at whatever the market price is that day, so selling after rates have risen locks in a loss just like selling a regular bond ETF would. The fund's design shrinks that price swing as maturity nears; it doesn't eliminate it entirely before then. Third, the amount you actually receive at termination can differ modestly from the yield figure quoted at purchase, depending on management fees and how the underlying bonds actually perform versus expectations. Fourth, on the flip side, a "duration held constant" regular bond ETF is not somehow loss-proof just because its duration doesn't change — in a sustained rate-hiking cycle, constant rotation means the fund never gets the chance to shorten its own exposure, so it can actually sit exposed to rate risk for longer, and more painfully, than a target-maturity fund would. Fifth, target-maturity funds aren't fully free of reinvestment risk either. The YTM quoted at purchase typically assumes interim coupon and principal payments get reinvested at that same rate; if market rates fall during the holding period, those interim cash flows can only be reinvested at the lower prevailing rate, nudging the realized return slightly below the originally quoted YTM. Regular bond ETFs see the opposite dynamic — their constant rotation into newly issued bonds means a rising-rate environment lets them continuously roll into higher-yielding paper, which works in the fund's favor on that one dimension even as it hurts on the price side.

## What Investors Should Take Away

Whether a bond ETF's name carries a maturity year isn't a cosmetic detail — it's a signal about a fundamentally different design philosophy for handling duration. A regular bond ETF rotates its holdings to keep duration permanently constant, so its rate sensitivity never shrinks no matter how long you've owned it. A target-maturity ETF holds its bonds without rotation until they mature, so duration shrinks naturally and converges to zero at a known end date. That single distinction explains both "why does this bond ETF still swing this much after years" and "why did I get a notice that my bond ETF is delisting." Which tool fits depends on whether the goal is positioning for rate moves with full flexibility, or locking in a reasonably predictable outcome by a specific date.

## Summary

- A regular bond ETF continuously rotates its holdings to hold duration at a constant target, so its interest rate sensitivity never fades with holding period and the fund has no maturity date.
- A target-maturity (defined-maturity) ETF holds its bonds to maturity without rotation, so duration shrinks naturally toward zero, and the fund distributes principal and delists at its stated termination date.
- Given the same rate shock, a target-maturity fund's price impact shrinks as its end date nears, and holding it to termination tends to converge toward the YTM quoted at purchase.
- Target-maturity ETFs are not principal-guaranteed and remain exposed to market price swings if sold before termination — the "like a deposit" comparison describes the end-of-term outcome, not the fund's behavior along the way.

## FAQ

### Is it a loss to sell a target-maturity bond ETF before its end date?
Not automatically, but you're selling at that day's market price. If rates rose after you bought in, you could be selling at an unrealized loss. The yield quoted at purchase only applies if you hold through to the fund's termination date.

### Does holding a regular bond ETF for a long time eventually offset earlier losses?
Not by design. Because the fund continuously rotates to keep duration at its target level, holding period alone doesn't reduce interest rate sensitivity. In a prolonged rate-hiking cycle, losses can persist rather than mean-revert.

### How is a target-maturity ETF different from just buying an individual bond?
The core effect is similar, but the ETF spreads your money across multiple issuers in one purchase, reducing single-issuer default risk, and it trades intraday like any stock. In exchange, it carries a management fee, and the final realized return can differ slightly from the quoted figure depending on fees and how the underlying bonds actually perform.

> ⚠️ This article is for informational and educational purposes only and is not a recommendation to buy or sell any specific financial product. The figures and examples cited illustrate past product launches and structures; actual terms and returns vary by issuer and over time, so always review the fund's prospectus before investing.
