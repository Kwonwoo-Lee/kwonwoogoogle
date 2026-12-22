---
slug: inventory-valuation-fifo-lifo-explained
title: "Inventory Valuation Methods Explained — How FIFO, Weighted Average, and LIFO Turn the Same Inventory Into Different Profit"
description: "Why identical purchases and sales can still produce different cost of goods sold and net income under FIFO, weighted average, and LIFO, with a worked numeric example and why IFRS bans LIFO."
order: 279
updated: 2026-12-22
keywords: ["what is inventory valuation method", "FIFO vs LIFO difference", "weighted average cost method explained", "how inventory valuation affects net income", "why is LIFO banned under IFRS", "FIFO LIFO stock analysis", "inventory valuation method net income"]
seo_audited: 2026-12-22
---

## Same Raw Material, Same Price, Different Cost of Goods Sold

Two companies in the same industry can buy identical raw materials at identical prices, sell identical quantities, and still report different cost of goods sold and net income. No one misreported a purchase price, and sales volumes aren't different either. The culprit is an accounting choice about which units sitting in the warehouse are assumed to have been sold first — the company's **inventory valuation method**. Because inventory of the same item is typically bought at different unit costs over time, deciding which purchase's cost gets assigned to this period's sales directly changes the size of cost of goods sold and net income. This lesson covers how FIFO, weighted average, and LIFO — three different assumptions about that cost flow — change the numbers in practice, and why the difference matters for comparing companies.

## What Inventory Valuation Actually Decides — A Cost Flow Assumption, Not a Physical One

Inventory valuation doesn't track which physical units actually left the warehouse first. It decides which purchase cost gets recognized as expense first on the books — a **cost flow assumption**. For commodities like oil, grain, or bulk chemicals, units bought earlier and later are often physically indistinguishable once mixed in storage, so there's frequently no way to verify which specific units were actually sold. Accounting standards sidestep that problem by letting companies pick one of a few assumptions and apply it consistently, regardless of the actual physical flow. **FIFO (First-In, First-Out)** assumes the earliest purchases are sold first. **Weighted average cost** assumes every unit on hand is sold at a single blended average cost across all purchases. **LIFO (Last-In, First-Out)** assumes the most recently purchased units are sold first. All three methods start from the exact same purchases and the exact same sales — they only disagree on which purchase's cost gets expensed first.

## Seeing the Gap in Numbers — A Year of Rising Prices

Assume raw material prices rise steadily over the year. A company makes three purchases of the same material:

| Purchase | Units | Unit cost | Total cost |
|---|---|---|---|
| Q1 | 100 | $10 | $1,000 |
| Q2 | 100 | $12 | $1,200 |
| Q3 | 100 | $14 | $1,400 |
| Total | 300 | avg $12 | $3,600 |

The company sells 200 units at $20 each, generating $4,000 in revenue, leaving 100 units in ending inventory. Here's how cost of goods sold and ending inventory differ by method:

| | FIFO | Weighted Average | LIFO |
|---|---|---|---|
| COGS calculation | Q1 + Q2 batches ($1,000 + $1,200) | 200 units × $12 avg | Q3 + Q2 batches ($1,400 + $1,200) |
| Cost of goods sold | $2,200 | $2,400 | $2,600 |
| Gross profit (Revenue $4,000 − COGS) | $1,800 | $1,600 | $1,400 |
| Ending inventory (book value) | $1,400 | $1,200 | $1,000 |

The purchases, the sales, and the actual cash that changed hands are identical across all three columns — only the accounting assumption changed — yet gross profit swings from $1,800 down to $1,400. FIFO expenses the oldest, cheapest purchases first, which pushes COGS down and profit up, while the inventory left on the balance sheet gets valued at the most recent, highest cost. LIFO does the opposite: it expenses the most recent, most expensive purchases first, pushing profit down, while the remaining inventory stays valued at the oldest, cheapest cost — often well below current replacement cost. Weighted average lands somewhere between the two extremes.

## When Prices Fall, the Relationship Flips Completely

The table above assumes an **inflationary** environment, where purchase costs keep rising. Under those conditions, FIFO produces the highest profit and the highest inventory book value, while LIFO produces the lowest profit and the lowest inventory book value. But in a **deflationary** environment, where purchase costs are falling, this relationship reverses entirely. The most recently purchased units are now the cheapest, so LIFO — expensing those cheap recent units first — produces the highest reported profit, while FIFO — expensing the expensive older units first — produces the lowest. In other words, neither method is permanently "the one that inflates profit." Which one looks more aggressive depends entirely on whether input costs are rising or falling at the time. This is exactly why industries with volatile commodity input costs — oil refining, chemicals, steel, semiconductor materials — see inventory valuation method play a noticeably larger role in swinging quarterly results.

## Why Only U.S. Filings Carry a "LIFO Reserve" Line

There's one structural difference every investor should know. **International Financial Reporting Standards (IFRS) prohibit LIFO entirely.** Companies that report under IFRS — including Korean listed companies and most non-U.S. companies worldwide — can only choose among FIFO, weighted average, and specific identification; LIFO simply isn't on the menu. **U.S. GAAP, by contrast, still permits LIFO.** Under U.S. tax law, using LIFO during periods of rising prices pushes cost of goods sold higher and taxable income lower, which is a real tax advantage — one reason a meaningful share of U.S. commodity-heavy companies (oil refiners, chemical producers, and others) still use LIFO today. In exchange, U.S. accounting rules require any company using LIFO to disclose, in a footnote, what its inventory would have been worth under FIFO instead — the **LIFO reserve**. That disclosure lets an analyst reverse-engineer how much LIFO is understating reported inventory, and what net income would look like restated to a FIFO basis. Companies reporting under IFRS, including Korean listed companies, never carry this line item, simply because LIFO isn't an option for them in the first place. If you're comparing gross margins between a U.S. commodity producer and a similar company reporting under IFRS, skipping this check can make one side's margin look artificially stronger or weaker than it really is.

## Why This Matters for Investors — Comparability and Method Changes

Few investors will ever calculate inventory valuation by hand, but the concept touches real investment decisions in a few places. First is **comparability within an industry**. When two commodity-exposed companies show different gross margins, the real question is whether that gap reflects genuine cost efficiency or simply a different accounting assumption. Companies reporting under the same framework (most Korean peers, for instance, both using FIFO or weighted average under IFRS) distort each other less, but comparing against a U.S. LIFO filer requires checking the LIFO reserve disclosure described above. Second is **disclosure around method changes**. Switching inventory valuation methods is a change in accounting policy, which must be disclosed in the financial statement footnotes along with its effect on reported results. If a company's margin suddenly improves around the same time it quietly switches methods, that's worth treating with the same scrutiny as the accrual issues covered in [earnings quality](/en/basics/earnings-quality-accruals/) — is the improvement coming from the business, or from the accounting choice? Third, since the inventory figure on the balance sheet itself depends on the method chosen, any inventory-turnover comparison tied to the [cash conversion cycle](/en/basics/cash-conversion-cycle/) across companies should first confirm both companies are using a comparable method.

## Where to Actually Find This Disclosure

Inventory valuation method isn't hidden information. In a company's financial statement footnotes — typically under "Significant Accounting Policies" or an "Inventories" note — the specific method used for each inventory category (raw materials, work-in-process, finished goods) is spelled out explicitly, and it's common for a single company to apply different methods to different inventory categories. In a U.S. 10-K filing, the inventory footnote states whether the company uses FIFO, LIFO, or weighted average, and if LIFO is used, the LIFO reserve figure sits right alongside it. It's an easy footnote to skip over in normal times, but during periods of sharp commodity price swings, that single line can be the key to understanding why a company's margin moved the way it did.

## Key Takeaways

- Inventory valuation method is an assumption about which purchase's cost gets expensed first on the books, not a record of the physical order units left the warehouse. FIFO, weighted average, and LIFO are the three main approaches.
- The same purchases and sales produce different cost of goods sold, gross profit, and ending inventory book value depending on the method used, and the direction of that effect flips between rising-price and falling-price environments.
- IFRS bans LIFO, so Korean and other IFRS-reporting companies don't have the option; only U.S. GAAP filers can use it, and they must disclose a LIFO reserve showing the FIFO-equivalent inventory value.
- Comparing gross margins across companies using different valuation methods can create an illusion of a cost advantage that doesn't actually exist, so checking the inventory footnote — and any method change — is worth the extra step.

## FAQ

### Can a company switch its inventory valuation method whenever it wants?
No. A change in inventory valuation method is treated as a change in accounting policy, which generally requires a justified reason and must be disclosed in the footnotes along with its effect on the financial statements. Frequent, unexplained switches aren't normal, and any such change is worth investigating.

### Does using FIFO mean a company is better run?
No. The valuation method only changes the reported size of profit — it says nothing about the underlying quality of the business. A company showing higher profit under FIFO during an inflationary period looks that way because of an accounting effect, not because it actually ran its operations better than a LIFO-using competitor.

### Does inventory valuation only affect the balance sheet?
No. Through cost of goods sold, it flows directly into gross profit, operating income, and net income on the income statement, and from there it indirectly affects the starting point for operating cash flow calculations. The inventory figure on the balance sheet and the profit figure on the income statement are two outcomes of the exact same accounting choice.

### Do individual investors really need to check this for every company?
Not every quarter. But when a company's gross margin diverges sharply from its industry peers during a period of fast-moving commodity prices, checking the inventory footnote to see whether that gap comes from genuine operating performance or simply a different valuation method is a quick way to avoid misreading the numbers.

> ⚠️ This article is for informational purposes only and is not investment advice. The numeric example in this article is a hypothetical illustration used to explain the concept and does not represent any real company or actual financial figures. Investment decisions and their outcomes are the sole responsibility of the investor.
