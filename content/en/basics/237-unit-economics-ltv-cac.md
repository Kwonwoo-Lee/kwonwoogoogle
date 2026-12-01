---
slug: unit-economics-ltv-cac
title: "What Is Unit Economics? Reading a Growth Company's Real Profitability Through LTV and CAC"
description: "Why do money-losing companies get valued so highly? Unit economics — customer lifetime value (LTV), acquisition cost (CAC), the 3:1 rule, and payback period — explains what separates healthy growth from a structural money pit."
order: 237
updated: 2026-12-01
keywords: ["what is unit economics", "LTV CAC explained", "LTV to CAC ratio", "customer lifetime value explained", "customer acquisition cost explained", "CAC payback period", "unit economics startup", "LTV CAC 3 to 1 rule"]
seo_audited: "2026-12-01"
---

## Why Does a Loss-Making Company Get Valued in the Billions?

Some companies double revenue every year and still post an operating loss. Judged purely on the income statement, that looks like a business that can't make money — yet the market often prices these companies far above profitable, mature businesses in the same space. [Valuing Companies Across Their Life Cycle](/en/basics/corporate-life-cycle-valuation/) explained why growth-stage companies get valued on price-to-sales instead of P/E, but underneath that framing sits an unstated question: even if the company as a whole is unprofitable today, does each individual customer it signs up actually make money? **Unit economics** is the tool built to answer exactly that. Instead of looking at the company's overall income statement, it breaks profitability down to the level of a single customer — and once you can do that, you can tell the difference between a loss that resolves itself as the business scales and a loss that gets structurally worse the bigger the company gets.

## Unit Economics: Profitability at the Level of One Customer

Unit economics measures how much profit a single unit — typically one customer, sometimes one order or one subscription — generates for the business. The basic formula is: unit economics = the lifetime revenue a customer generates (LTV) minus the cost of acquiring that customer (CAC) minus the cost of serving them. A company-wide income statement blends millions of customers together with every fixed cost the business carries, which makes it hard to tell whether rising revenue alongside a loss means "we just haven't scaled up enough yet to cover fixed costs" or "we lose more money the more customers we add." Unit economics is the lens that separates those two stories. It matters most for subscription software (SaaS), e-commerce, and delivery or ride-hailing platforms — business models that have to keep buying new customers through marketing spend, and where the cost of acquiring a customer is paid upfront while the return on that customer arrives gradually over time.

## LTV: Why It Should Be Measured in Gross Margin, Not Revenue

LTV (lifetime value) is the total profit a customer generates over their entire relationship with the company. The simplest version multiplies average order value by purchase frequency by average retention — but that calculation is misleading on its own, because after subtracting the cost of goods sold (hosting costs, payment processing fees, logistics), what's left over can be far smaller than the top-line revenue suggests. The standard used in venture capital, as laid out by the U.S. firm a16z, is to calculate LTV from **gross margin** dollars, not revenue dollars — the sum of gross profit a customer generates over their average retention period. Average retention is usually estimated as 1 divided by the monthly churn rate: a 5% monthly churn rate implies an average customer lifetime of about 20 months. How that churn rate gets estimated turns out to be one of the biggest sources of distortion in this whole framework, which the pitfalls section below covers.

## CAC: Ad Spend Alone Understates the Real Number

CAC (customer acquisition cost) is the average cost of winning one new customer. The most common mistake is counting only advertising spend. a16z defines CAC as the full cost of acquiring a customer — advertising, yes, but also sales team salaries and the overhead of running a marketing organization. In B2B businesses where a sales rep closes each deal directly, sales salaries often dwarf ad spend, so leaving them out of the CAC calculation produces a number that looks far healthier than reality. CAC is typically calculated as total sales-and-marketing spend over a period divided by the number of new customers acquired in that same period — and what gets included in the numerator can change the result by several multiples for the exact same company.

## The LTV:CAC Ratio and the 3:1 Rule — Where It Came From and Why It's Not Gospel

Once LTV and CAC are each calculated, dividing one by the other gives the most frequently cited number in unit economics: the **LTV:CAC ratio**. The rule of thumb most commonly cited in the industry is that LTV should run at least three times CAC — a 3:1 ratio. This benchmark is widely attributed to David Skok of Matrix Partners, who popularized it around 2010 in his influential "SaaS Metrics 2.0" writing, and it has since become something close to an unwritten threshold startups aim for when raising venture funding. Treating it as a pass/fail line is a mistake, though. A ratio well below 3 is a real warning sign that the company loses money on every customer it adds — but a ratio that's unusually high (say, 7 or 8-to-1) isn't automatically good news either; it can just as easily signal that the company is being too conservative with marketing spend and leaving growth on the table. In practice, the "right" ratio depends on the industry, how mature the market is, and how intense the competition is — it's a relative signal, not an absolute score.

## CAC Payback Period: The Cash Problem the Ratio Alone Can't Show

Even a healthy LTV:CAC ratio can hide a separate problem: how long it takes to actually get that money back. That's what the **CAC payback period** measures — the time it takes for the gross profit a customer generates to repay the cost of acquiring them, usually calculated as CAC divided by (average monthly revenue per customer times gross margin). A company could show a 10:1 LTV:CAC ratio built on a ten-year customer lifetime, yet still face a three-year payback period — meaning the business has to fund that customer's acquisition cost out of pocket for three years before it sees the money back. The faster a company grows, the more cash it burns in the meantime. A commonly cited benchmark for SaaS companies treats a payback period of 12 to 18 months as healthy, though enterprise SaaS companies with low churn and large contracts can tolerate 18 to 24 months, while consumer subscription businesses — which tend to churn faster — are usually expected to recover costs more quickly. In short: the LTV:CAC ratio answers "does this business eventually make money?" while payback period answers "can the company survive long enough to collect it?" — two different questions.

## A Worked Example (Hypothetical Numbers)

The figures below are illustrative only, not drawn from any real company. Subscription company A spends ₩100,000 (about $75) to acquire a customer who pays ₩10,000 a month at a 70% gross margin, with 5% monthly churn. Average lifetime works out to 1 ÷ 5% = 20 months, giving LTV = ₩10,000 × 70% × 20 = ₩140,000. LTV:CAC comes out to 1.4 — well short of the 3:1 benchmark. Payback period is roughly ₩100,000 ÷ (₩10,000 × 70%) ≈ 14.3 months, which looks fine in isolation, but since LTV itself barely clears CAC, growing the customer base makes the business's overall economics worse, not better. Rival company B spends the same ₩100,000 per customer but manages churn down to 2% a month, stretching average lifetime to 50 months. Its LTV reaches ₩10,000 × 70% × 50 = ₩350,000, for an LTV:CAC of 3.5 — clearing the benchmark — with a similar 14-month payback period. Same price, same acquisition spend, and the only difference between the two companies is churn — yet it's enough to flip the unit economics from broken to healthy. Since lower churn usually traces back to something like [switching-cost moats](/en/basics/economic-moat-explained/), unit economics is, in a sense, a way of translating an abstract idea like "competitive advantage" into a concrete number.

## Common Ways This Metric Gets Distorted

Because the calculation leans on assumptions, the same company can report very different LTV:CAC numbers depending on what's included. A few distortions show up repeatedly in pitch decks and investor materials:

- **Dropping sales salaries from CAC**: counting only ad spend in the numerator understates CAC and makes the ratio look better than it is.
- **Calculating LTV off revenue instead of gross margin**: skipping the gross-margin multiplier inflates LTV most for businesses with high cost of goods sold.
- **Using only early-adopter cohort churn**: a company's first, most enthusiastic customers typically churn less than the broader market it will eventually serve, so basing LTV on that early cohort overstates it.
- **Reporting the average while ignoring the distribution**: if LTV is propped up by a handful of outsized customers, the "typical" customer's unit economics can be far worse than the headline average suggests.

None of this requires bad faith — these distortions can creep in without anyone intending to mislead. That's why checking what, exactly, is included in a reported LTV:CAC or payback figure (are sales salaries in CAC? Is LTV built on revenue or gross margin? Which cohort's churn was used?) matters more than taking the headline number at face value.

## Why "Unprofitable" Isn't One Thing

The real value of unit economics is that it separates two very different situations hiding behind the single word "unprofitable." As [Valuing Companies Across Their Life Cycle](/en/basics/corporate-life-cycle-valuation/) covered, growth-stage companies routinely post accounting losses because they're spending upfront on marketing and infrastructure to win new customers. If the unit economics underneath that spending are healthy — a solid LTV:CAC ratio and a manageable payback period — the loss simply reflects money being spent today to acquire customers who, individually, will eventually be profitable. That company could become profitable quickly just by slowing growth spending. But if the unit economics are negative — if adding each new customer makes the losses bigger rather than smaller — then rising revenue won't fix anything; the losses compound as the company scales, and the whole model becomes fragile the moment outside funding dries up. Revenue growth by itself can't distinguish between these two stories; the question has to be asked at the level of a single customer.

## What Investors Should Take Away

Individual investors rarely calculate unit economics themselves — for private startups, the numbers mostly live in pitch decks and investor materials, and even public companies rarely disclose LTV or CAC with much granularity. Still, understanding the framework helps in three concrete ways. First, it reframes how to evaluate a loss-making growth company: instead of stopping at "revenue grew X%," the real question becomes whether that growth is profitable at the customer level. Second, how specifically and consistently a company discloses churn, revenue per customer, and marketing efficiency on earnings calls is itself a signal of whether management actually understands and manages its own unit economics. Third, healthy unit economics and being profitable right now are not the same thing — if a company is acquiring customers faster than its payback period allows it to recover cash, it may need continued outside funding even while each individual customer is, eventually, profitable. Unit economics tells you about the quality of the growth; whether the company has the cash runway to sustain that growth is a separate question that has to be checked on its own.

## Summary

- Unit economics measures whether a single customer is profitable, calculated as lifetime value (LTV) minus customer acquisition cost (CAC) minus the cost of serving that customer — a different question than whether the whole company is profitable today.
- LTV should be built on gross margin, not revenue; CAC should include sales salaries and marketing overhead, not just ad spend — leaving either out produces a misleadingly favorable number.
- The 3:1 LTV:CAC rule of thumb is a widely used benchmark, not an absolute threshold; a healthy ratio also needs a manageable CAC payback period (commonly 12–18 months) to confirm the business can fund its own growth.
- Common distortions include excluding sales salaries from CAC, calculating LTV off revenue, and using early-adopter churn rates that don't reflect the broader customer base.
- The real use of this framework is distinguishing a loss funded by healthy unit economics from a structural loss that compounds as the company scales — revenue growth alone can't tell the two apart.

## FAQ

### Is the 3:1 LTV:CAC ratio a strict requirement?
No. It's a widely cited rule of thumb from the venture capital world, and the "right" ratio varies by industry and growth stage. A ratio that's unusually high can even suggest a company is under-investing in growth it could otherwise afford.

### Can a company with healthy unit economics still fail?
Yes. Even if every individual customer is eventually profitable, a company that acquires customers faster than its payback period allows can run out of cash funding that growth before outside financing comes through. Unit economics and cash runway are related but separate questions that both need checking.

### Where can I find LTV and CAC for a public company?
Most public companies don't disclose detailed LTV or CAC figures on a regular basis. Some subscription-software and platform companies voluntarily share related metrics — churn rate, revenue per customer — on earnings calls or in investor materials, but calculation methods differ enough across companies that direct comparisons should be made carefully.

> ⚠️ This article is for informational and educational purposes only and is not investment advice regarding any company or industry. The numeric example above is a simplified, hypothetical illustration; actual unit economics vary significantly by business model and disclosure practice.
