---
slug: alternative-data-trading
title: "Alternative Data Trading: Reading Revenue Before Earnings With Card Panels and Satellite Imagery"
description: "How funds use credit card spending panels, satellite parking-lot counts, and trade-customs data to estimate revenue weeks before earnings, and where that edge breaks down."
order: 134
updated: 2026-12-04
keywords: ["alternative data trading", "alternative data investing", "credit card spending data stocks", "satellite imagery trading stocks", "alt data hedge funds", "how to use alternative data investing", "earnings prediction alternative data", "nowcasting stock market"]
seo_audited: 2026-12-04
---

## Earnings Day Isn't Always the First Time the Number Exists

The usual assumption is that earnings day is when you first find out how much revenue a company actually made. For a fund running an **alternative data trading** process, that's backwards. By the time the official report lands, they've already spent weeks watching weekly credit card transaction volumes, counting cars in satellite photos of store parking lots, and reading monthly customs export figures — so the earnings release isn't new information, it's a confirmation of a number they already estimated. Lesson 101's [LLM News Sentiment Trading](/en/strategies/llm-news-sentiment-trading/) is about reading text that already exists, faster than a human can. Alternative data is a different move entirely: it tries to estimate the underlying business activity itself — before any news, filing, or press release describing it ever gets written. It's also a different category from lessons 33 and 37's congressional and insider-cluster tracking, which follow data that companies and officials are legally required to disclose. Alternative data is commercially licensed, not legally mandated.

## What Counts as Alternative Data: Four Core Categories

"Alternative data" is the catch-all term for anything that isn't a company's own financial statements or regulatory filings — any unstructured or semi-structured signal captured from outside the company itself. In practice, four categories dominate real-world use.

| Data type | What it captures | Typical use case |
|---|---|---|
| Credit/debit card transaction panels | Actual payment counts and dollar volume flowing into specific merchants or brands | Weekly revenue trend estimates for retail and restaurant chains |
| Satellite and aerial imagery | Store parking lot car counts, shadows cast by oil storage tanks, visible factory activity | Estimating retail foot traffic or commodity inventory levels |
| Web and app usage data | App download counts, website traffic, job posting volume | Estimating user growth for mobile and subscription businesses |
| Trade and customs statistics | Export/import volume and value, broken down by product and country | Leading indicator for export-heavy sectors like semiconductors and shipbuilding |

These four sources capture very different things, but they share one property: the underlying data is generated at (or very close to) the moment real economic activity happens — not on whatever date the company chooses to announce it. South Korea's customs service, for instance, publishes monthly export statistics around the 10th of each month, and local research desks routinely cite them as a weeks-ahead read on export-heavy sectors like semiconductors, shipbuilding, and autos.

## The Mechanism: Nowcasting Revenue Instead of Waiting for the Filing

Traditional fundamental analysis has to wait for a company to close its books and publish results — typically four to six weeks after quarter-end, sometimes longer. Alternative data trading tries to fill that gap through "nowcasting": estimating the current state of a business using near-real-time proxy signals instead of waiting for the official number. Simplified, the process runs through four steps.

1. **Data ingestion**: commercially licensed data streams — from card networks, satellite imagery vendors, app analytics firms — arrive weekly or daily.
2. **Sample correction**: the raw panel is adjusted for coverage bias — what share of total consumers it represents, and which age groups or regions it's skewed toward — and scaled up to approximate total market size.
3. **Nowcast estimate**: the corrected signals are combined into a proprietary estimate, such as "quarterly revenue is tracking roughly X% year-over-year."
4. **Comparison against consensus**: that estimate is checked against the average sell-side analyst forecast, and a position is only considered when the nowcast diverges clearly from consensus.

<figure class="diagram">
  <img src="/static/img/charts/en/alternative-data-trading.svg" alt="Diagram showing credit card spending data, satellite parking-lot counts, and customs export statistics feeding into a nowcast estimation model, which is then compared against analyst consensus and branches into either a position worth reviewing or a no-signal hold decision" loading="lazy">
  <figcaption>The basic structure of alternative data trading: three unstructured data streams feed a nowcast model, and only a clear gap against consensus turns that estimate into an actual trading decision.</figcaption>
</figure>

## Traditional Fundamentals vs. Alternative-Data Nowcasting

| | Traditional fundamental analysis | Alternative-data nowcasting |
|---|---|---|
| Update frequency | Once per quarter (earnings day) | Weekly, sometimes more often |
| Lag | Typically 4-6 weeks after quarter-end | Days to roughly 1-2 weeks after the activity occurs |
| Cost | Essentially free, from public filings | Licensing costs reportedly run from tens of thousands to well over a million dollars a year |
| Access | The same filings are available to everyone | Often sold under institutional-only contracts, limiting retail access |
| Core risk | Accurate, but slow to arrive | Fast, but carries real sampling bias and noise, and is hard to verify out of sample |

The trade-off is explicit: alternative data's edge is speed; traditional disclosure's edge is verified accuracy and equal access. In practice, a common structure is to use alternative data to form a directional view early, then let the official earnings print confirm or reject that view.

## A Worked, Hypothetical Nowcasting Example

This is a simplified, illustrative example meant to show the mechanism, not actual model output. Suppose you're trying to estimate Q3 results for a mid-cap restaurant chain.

| Signal | Year-over-year change | Read |
|---|---|---|
| Card panel — transaction count at the chain's locations | +9.5% | Visit frequency is rising |
| Card panel — total dollar volume at the chain's locations | +13.2% | Average ticket size is also rising |
| Satellite parking-lot car counts (top 30 locations) | +6.8% | In-person foot traffic is up too |
| Sell-side consensus revenue growth estimate | +7.0% | What the market has already priced in |

Simply averaging the three alternative-data signals gives roughly +9.8% growth — clearly above the +7.0% consensus. If the trading rule is "only consider a position when the nowcast beats consensus by 2 percentage points or more," this case clears that bar. Whether that estimate actually holds up at the earnings release is a separate question, though: the card panel only covers a slice of total payment methods, and none of these signals say anything about cost lines like labor or input prices — so revenue could land exactly as estimated while operating margin still surprises in either direction.

## How Much Edge Does This Actually Have?

- Using satellite imagery to count daily car traffic at retail locations has been studied directly in academic work. A 2025 study presented at the American Economic Association's annual conference reported that satellite-derived store visit data had statistically meaningful predictive power for a firm's future cash flows and stock returns. That result, however, applies to a specific sample and time window — not a universal guarantee.
- In South Korea, one data vendor has stated it packages weekly card transaction counts and dollar volume for roughly 300 companies and 700-plus brands, and claims half of the world's top-10 hedge funds as customers. That's a vendor's own claim, not an independently verified figure, and should be treated with appropriate skepticism.
- Industry research firm Neudata estimated that hedge fund and asset manager spending on alternative data reached roughly $2.8 billion in 2025, up 17% year over year. Market-size estimates like this vary widely across research firms, so treat the specific number conservatively.
- On the other side, trade publication Risk.net has reported that many quant funds still struggle to extract consistent alpha from alternative data, quoting one hedge fund executive as saying "most firms are failing" at it. The data itself is abundant; turning it into a signal that's actually worth more than its cost remains difficult for most who try.

Put together, the fairest current read is this: alternative data has produced statistically meaningful results under specific, documented conditions, but consistently extracting that edge — net of its real cost — still appears to work for only a small subset of highly resourced players.

## Limitations Worth Taking Seriously

- **The access barrier is real for individual investors.** Satellite-derived imagery and national-scale card panels carry licensing costs that are generally out of reach outside institutional budgets. Free public sources, like Korea's customs export data, are a genuine exception — they're a legitimate entry point even without a large budget.
- **The sample itself may not represent the whole picture.** A card panel can be skewed toward a specific issuer or age cohort, and "car count" from satellite imagery can lump delivery trucks and employee vehicles in with actual customer visits.
- **Signal strength can decay over time.** One industry report claims that credit card data's predictive power for earnings surprises has measurably weakened over the past several years, attributing this to "crowding" — multiple funds watching the same data and trading on it similarly, which gets the information priced in before the official release. That claim comes from a single piece of reporting and hasn't been independently confirmed by a peer-reviewed study.
- **The legal boundary isn't always clean.** If a dataset was collected in a way that gets too close to a specific company's material non-public information, the line between legitimate alternative data and insider trading can blur. Past SEC enforcement actions involving expert networks and app-usage data illustrate exactly this gray zone. A vendor claiming its data is "anonymized and aggregated" is a marketing claim, not a legal guarantee.
- **Overfitting risk applies here just as much as anywhere else.** Lesson 85's [Walk-Forward Analysis](/en/strategies/walk-forward-analysis-overfitting/) discipline around in-sample versus out-of-sample testing doesn't disappear just because the input is a new kind of data. A model tuned to one company's card-panel quirks over one specific period may simply not transfer to a different company or a different time.

## FAQ

### Can an individual investor actually use alternative data?
The expensive, institutional-grade sources — national card panels, satellite imagery subscriptions — are generally out of reach. But free public data, like monthly customs export statistics, consumer sentiment surveys, or Google Trends search volume, counts as alternative data in the broad sense and is a realistic place to start.

### Does alternative data reliably predict earnings surprises?
No. The satellite-imagery research cited above found statistically meaningful predictive power under specific conditions, but there's equally real evidence that most funds fail to extract consistent alpha from these datasets. Even a correct revenue estimate says nothing about margins, which depend on cost factors these data sources don't capture at all.

### How is this different from LLM news sentiment trading?
Lesson 101's LLM sentiment approach reads the meaning of text that's already been published — news, filings, press releases. Alternative data goes a step earlier: it tries to estimate real economic activity — payments, visits, exports — that hasn't been written into a news story yet. One is reading faster; the other is trying to see the event before it becomes a story at all.

### Is using this kind of data legal?
Using legitimately licensed, aggregated, anonymized data is not itself illegal. The risk arises when a dataset sits too close to a specific company's undisclosed material information — which is why checking a vendor's collection methodology and legal review matters before relying on any alternative-data feed.

## Summary

- Alternative data trading uses unstructured signals a company doesn't publish itself — card transaction panels, satellite imagery, web/app usage, and trade statistics — to nowcast revenue before the official earnings release.
- It runs through ingestion, sample correction, nowcast estimation, and a comparison against analyst consensus, and typically only triggers a position when the gap against consensus is clear.
- Academic research on satellite-derived store visits has shown statistically meaningful predictive power, but industry reporting also shows many quant funds still fail to turn alternative data into consistent alpha.
- Licensing cost and access barriers, sampling bias, signal decay over time, and an unclear legal boundary around material non-public information are all real structural limits to weigh before relying on this approach.
- Individual investors are realistically better served starting with free public sources like customs export data rather than trying to replicate expensive institutional-grade feeds without the same verification infrastructure behind them.
