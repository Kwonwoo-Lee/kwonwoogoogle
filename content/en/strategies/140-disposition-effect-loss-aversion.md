---
slug: disposition-effect-loss-aversion
title: "The Disposition Effect: Why Traders Sell Winners Fast and Hold Losers Too Long"
description: "Why investors sell winning positions early and ride losing ones, the prospect-theory explanation, and concrete fixes like pre-set stops and trade journaling."
order: 140
updated: 2026-12-10
keywords: ["disposition effect trading", "why do investors hold losing stocks", "sell winners too early", "loss aversion investing", "disposition effect psychology", "how to overcome disposition effect", "prospect theory trading", "pre-committed stop loss"]
seo_audited: 2026-12-10
---

## What the Disposition Effect Actually Is

Open almost any trading account and the same pattern tends to show up. A position ticks up a little and the urge to lock it in kicks in immediately — "before it gives it back." A position drops, and the instinct flips entirely — "it'll come back eventually," so it sits there for months or years. This pattern has a name. The **disposition effect** is the tendency to sell winning positions relatively quickly while holding losing positions relatively long. Economists Hersh Shefrin and Meir Statman formalized it in a 1985 paper whose title says everything: "The Disposition to Sell Winners Too Early and Ride Losers Too Long."

This lesson isn't about a specific entry technique. It's about a psychological trap that sits underneath almost every exit decision, regardless of which strategy generated the entry. No matter how good a signal is, if the exit gets dragged around by the disposition effect, the strategy's actual edge erodes in execution. Lesson 122 on [averaging down vs. pyramiding](/en/strategies/averaging-down-pyramiding/) mentioned this concept briefly. This lesson treats the disposition effect as its own subject — why it happens, what the data actually shows, and what can realistically be done about it.

## Why It Happens: Prospect Theory and Loss Aversion

The theoretical root goes back to Daniel Kahneman and Amos Tversky's 1979 **prospect theory**. Their experiments showed that people evaluate gains and losses relative to a reference point — usually the purchase price — rather than in absolute terms. The resulting value function has two notable shapes.

- **Concave in the gain domain.** Small gains get locked in readily, because a certain small win feels psychologically safer than an uncertain larger one.
- **Convex in the loss domain.** Once already in a loss, people become more willing to accept added uncertainty — including the chance of digging the hole deeper — if it means avoiding the discomfort of confirming the loss right now.

**Loss aversion** sits on top of this: a loss of a given size hurts more than a gain of the same size feels good. You'll often see a figure like "losses hurt roughly twice as much as equivalent gains feel good" — that number comes from specific experimental conditions and is widely repeated as a rule of thumb, not a fixed law that applies to every person and every situation. What matters is the direction, not the exact multiplier: the motivation to avoid a loss is systematically stronger than the motivation to capture a gain of equal size, and that asymmetry produces two opposite behaviors at once — locking in gains fast, deferring losses indefinitely.

<figure class="diagram">
  <img src="/static/img/charts/en/disposition-effect-loss-aversion.svg" alt="Left panel shows the prospect theory value function with a gently curved gain region where small profits get taken quickly and a steeper loss region where realizing losses feels more painful, and the right panel compares real sell-rate data for winning versus losing positions as a bar chart" loading="lazy">
  <figcaption>The prospect-theory value function (left) is steeper in the loss region than the gain region — an equal-sized move hurts more on the downside. The right panel shows this psychology actually shows up in real sell-rate data.</figcaption>
</figure>

## What the Data Actually Shows

The disposition effect isn't just a theory — it has been repeatedly confirmed in real trading records. Economist Terrance Odean's analysis of roughly 10,000 U.S. individual brokerage accounts found that investors sold winning positions at about 1.5 times the rate they sold losing ones. Similar patterns show up outside the U.S. A Korea Capital Market Institute (KCMI) study of Korean retail accounts found that, among stocks held 10 days or longer, 11% of winning positions were sold compared to only 5% of losing positions — more than double the sell rate for winners.

These are results from specific studies with specific samples and time periods, not universal constants that apply identically to every market or every trader. What's consistent across independent studies is the direction of the effect, not necessarily the exact multiplier. There's also a notable exception worth knowing: Odean's research found the pattern actually reverses in December, driven by tax-motivated loss selling at year-end. Lesson 117 on [tax-loss harvesting](/en/strategies/tax-loss-harvesting-wash-sale/) covers exactly this window — a case where an external incentive (the tax code) temporarily overrides the psychological default.

## Comparing Two Approaches: Intuitive Exits vs. Pre-Committed Rules

Look closely at the moment a disposition-driven decision actually happens, and there's a common thread: the sell decision gets made in real time, while the position is actively moving. The most direct way to stop that moment's emotion from running the show is to make the decision before that moment arrives.

| | Intuitive exits | Pre-committed rules |
|---|---|---|
| When the exit is decided | In real time, as price moves | At entry, alongside the buy |
| What drives the decision | In-the-moment emotion and intuition | Rules and orders set in advance |
| Handling a loser | "Just a bit more room" — extend the hold | Mechanical exit at a pre-set stop level |
| Handling a winner | "Lock it in before it reverses" | Hold to a pre-set target or trailing stop |
| Exposure to the disposition effect | High — loss aversion acts directly on the decision | Lower — less room for emotion to intervene at execution |
| Prep required | Little to none | Define stop and target levels, in numbers, at entry |

Intuitive exits aren't automatically irrational — reassessing a position when genuinely new information arrives (an earnings miss, a broken thesis) is a real skill. The problem is that a rational re-evaluation and "I'm just hoping to get back to even" look identical from the outside: both show up as "didn't sell." The point of pre-committed rules is separating those two cases in advance. Fixing a stop and a target in numbers at entry narrows the window for in-the-moment emotion to take over.

## A Worked Example: Same Three Positions, Different Exit Rules

This is a simplified illustrative example, not a backtested result. An investor puts $1,000 into each of three positions, which move +30%, -10%, and -25% over the following year.

**Disposition-driven exits:** the +30% position gets sold early at +8% out of fear of giving it back; the -10% and -25% positions are held, waiting to "get back to even." Realized P&L is +$80 from the early sale, and the other two positions still sit as unrealized losses of -$100 and -$250. Total portfolio result: 80 − 100 − 250 = **−$270**.

**Rule-based exits:** at entry, every position gets a -15% stop and a trailing target. The -10% position never hits the stop and closes at -10%. The -25% position is mechanically stopped out at -15%, locking in -$150. The +30% winner rides the trailing stop to the full gain. Total portfolio result: 300 − 100 − 150 = **+$50**.

Same three positions, same underlying price paths — the only variable that changed is the exit rule. This doesn't prove rule-based exits always win; a trailing stop can cut a winner off too early, and a fixed stop can get triggered by ordinary noise. What the example does show structurally is that disposition-driven exits are systematically biased toward short gains and long losses, while rule-based exits at least let you choose the direction of that bias in advance.

## Other Biases That Compound the Effect

The disposition effect rarely works alone. A few related biases tend to reinforce it.

- **Anchoring to the purchase price.** The entry price becomes a fixed reference point — "get-even-itis" — even though the market has no memory of what anyone paid. It's a number irrelevant to the investment thesis that keeps driving the exit decision anyway.
- **Myopic loss aversion.** A concept from Richard Thaler and Shlomo Benartzi: checking a position more often means witnessing more short-term dips, which triggers the loss-aversion response more frequently. Someone checking their account ten times a day sees far more "loss moments" than someone checking once a month.
- **An overconfidence feedback loop.** A 2024 study by Gödker, Odean, and Smeets proposes that the disposition effect can feed overconfidence: if investors gauge their own skill by counting realized wins, a habit of locking in gains quickly can reinforce "I'm good at this" regardless of actual portfolio performance. This is a correlation the study observed, not proof of causation.

## Practical Ways to Reduce It

Claiming the disposition effect can be eliminated entirely would be an overstatement. What's realistic is designing habits that reduce its influence.

1. **Fix a stop and a target in numbers at entry, not after the price starts moving.** By the time price has already moved against you, emotion is already in the room. As in Lesson 6 on [risk-reward and money management](/en/strategies/risk-reward-money-management/), writing down how many R you're willing to lose on a position before entering is the starting point.
2. **Use mechanical orders where possible.** Pre-set stop-loss and trailing-stop orders shrink the window in which a real-time decision has to be made at all — letting an order execute rather than a person deciding in the moment is itself a defense against loss aversion.
3. **Deliberately check prices less often.** The simplest way to reduce myopic loss aversion is reducing how often a position gets looked at — especially for longer-horizon holdings that rarely need a same-day decision.
4. **Reframe the exit question around opportunity cost, not the purchase price.** Instead of "will this get back to even," ask "is leaving this money here better than putting it anywhere else, right now." The purchase price never enters that question.
5. **Write down the reasoning at the moment of the decision.** Noting whether a hold was driven by a genuine reassessment or by get-even-itis makes it possible to tell the two apart later. A trade journal is the only reliable way to check whether the same mistake keeps repeating.

## FAQ

### Does the disposition effect affect every investor equally?
Research tends to find it more pronounced among less-experienced retail investors. Institutional traders and professionals show a weaker version of it, generally attributed to a heavier reliance on pre-set rules and formal risk management rather than real-time judgment. That doesn't mean any group is fully immune.

### Isn't a mechanical stop-loss sometimes worse than just holding?
Not always better, no — a mechanical stop can get triggered by ordinary noise, and that itself is a cost. The real question isn't whether to use a stop at all, but when and under what state of mind the level was set. A stop chosen after the price has already moved against you has likely already been shaped by the disposition effect.

### Can the disposition effect be traded against, rather than just avoided?
Some researchers have proposed that stocks with a large base of underwater holders (the "capital gains overhang") may see muted price moves in some conditions, since disposition-driven sellers are reluctant to realize losses even as price falls. This remains an active and unsettled area of academic research, not a validated, tradable signal.

## Summary

- The disposition effect is the tendency to sell winning positions quickly and hold losing ones for far longer, explained by prospect theory's value function (gentle in the gain domain, steep in the loss domain) and loss aversion.
- Odean's research (winners sold at roughly 1.5x the rate of losers) and KCMI data from Korean accounts (11% vs. 5% sell rates) support this pattern empirically, though these are results from specific studies, not universal fixed figures.
- The pattern reverses in December due to tax-motivated selling — exactly the window Lesson 117 on tax-loss harvesting is built around.
- Anchoring to the purchase price, myopic loss aversion, and an overconfidence feedback loop tend to compound with the disposition effect rather than operate independently of it.
- Fixing stop and target levels in numbers at entry, using mechanical orders where possible, checking prices less often, and journaling the reasoning behind exit decisions are practical, realistic ways to reduce — not eliminate — the disposition effect's influence.
