---
slug: monte-carlo-simulation-risk-of-ruin
title: "Monte Carlo Simulation for Trading: Testing Risk of Ruin and Drawdown Distribution"
description: "Monte Carlo simulation reshuffles backtest trades to reveal the drawdown range and risk of ruin a single equity curve can hide."
order: 144
updated: 2026-12-14
keywords: ["Monte Carlo simulation trading", "Monte Carlo backtest risk of ruin", "drawdown distribution simulation", "risk of ruin formula trading", "trade sequence randomization backtest", "FTMO challenge Monte Carlo", "backtest validation method", "probability of ruin trading strategy"]
seo_audited: 2026-12-14
---

## Why One Backtest Result Isn't Enough: Sequence Risk

A common trap: a two-year backtest produces a smooth, steadily rising equity curve, and that single result gets treated as proof the strategy is sound. But that curve is really just one path out of an enormous number of paths the same strategy could have produced. Give 100 trades the exact same win rate and reward-to-risk ratio, but deal the wins and losses out in a different order, and the equity curve in between start and finish can look completely different — sometimes calm, sometimes brutal. This is **sequence risk**: the risk that comes purely from the order trades happen to land in, independent of whether the underlying edge is real.

Take a strategy with a 55% win rate and an average 1.5:1 reward-to-risk ratio — a system with genuinely positive expectancy over the long run. Now suppose the live account happens to open with seven or eight losing trades in a row. Streaks like that aren't rare outliers for a 55%-win-rate system; they show up routinely in a long enough history. The danger is timing: if that losing streak lands early, before any profit cushion has built up, the account can blow through a prop-firm trailing drawdown limit (see [Lesson 53](/en/strategies/prop-firm-challenge-trailing-drawdown/)) or simply run out of capital — even though the strategy's long-run expectancy never changed. Where [walk-forward analysis](/en/strategies/walk-forward-analysis-overfitting/) (Lesson 85) answers "is this edge real, or did I curve-fit it to history," Monte Carlo simulation answers a different question entirely: "assuming the edge is real, how deep a hole might bad luck still force me through?"

## What Monte Carlo Simulation Actually Does

The mechanics are simpler than the name suggests. Take the list of individual trade outcomes a backtest produced — say, 150 trades over two years, each with its own P&L or R-multiple — and treat that list as raw material. Reorder or resample it randomly, thousands of times, to generate thousands of alternate equity curves built from the exact same trades.

1. Pull the list of individual trade results from the backtest.
2. Randomly reorder or resample that list.
3. Apply the reordered sequence to build one simulated equity curve.
4. Repeat steps 2-3 hundreds or thousands of times, stacking up a large population of differently-shaped equity curves.
5. Extract the **distribution** of outcomes across that population — max drawdown, final return, and how often any given curve breaches a specific threshold.

<figure class="diagram">
  <img src="/static/img/charts/en/monte-carlo-simulation-risk-of-ruin.svg" alt="A fan chart showing that for a strategy with a fixed win rate and reward-to-risk ratio, the single historical backtest path (orange line) finished strong, while thousands of Monte Carlo resampled paths (gray lines and the blue percentile band) show a meaningful share drifting down toward a ruin threshold (red dashed line)" loading="lazy">
  <figcaption>The historical backtest curve is only one draw from a wide range of paths the same edge could have produced. Monte Carlo simulation reorders the same trades to expose the full range of outcomes bad luck alone could have caused.</figcaption>
</figure>

The key idea: the statistical properties of each trade (its win/loss size) stay fixed — only the order in which they occur is randomized. This isn't a test of whether the edge is real; it's a statistical estimate of how rough the ride could get even when the edge is exactly as advertised.

## Shuffling vs. Bootstrapping: Two Ways to Resample

There are two common implementations, and they answer slightly different questions.

| | Shuffle (sampling without replacement) | Bootstrap (sampling with replacement) |
|---|---|---|
| Mechanics | The same 150 trades are reordered randomly | 150 trades are drawn randomly from the pool, with repeats allowed (some trades appear multiple times, others not at all) |
| Trade composition | Identical set of 150 trades every run, just reordered | Composition itself changes from run to run |
| Strength | Simple to implement; preserves the exact observed win/loss distribution | Captures rarer scenarios where an extreme loss happens to repeat, exploring a wider range of plausible futures |
| Limitation | Can't produce any outcome more extreme than what's already in the sample | Can produce distributions wider than what the sample size really supports, so results need to be read with the original sample size in mind |

In practice, running both and comparing is a useful sanity check. If the two methods broadly agree, the trade sample is likely stable enough to draw conclusions from. If they diverge sharply, that's usually a sign the sample itself is too small or too skewed to support firm conclusions either way.

## A Worked Example (Hypothetical Numbers)

To make this concrete, here's a purely illustrative example — not a real backtest result.

- Hypothetical strategy: 100 trades, 55% win rate, average winner 1.5R, average loser 1R
- Historical backtest max drawdown: -18%
- After 5,000 Monte Carlo runs, the distribution of max drawdown across those 5,000 simulated curves shows:
  - Median (50th percentile) max drawdown: roughly -22%
  - 5th percentile (near-worst-case) max drawdown: roughly -38%
  - Probability of hitting a -30% drawdown: roughly 17%

The point this illustrates: the single historical -18% result looks reassuring, but the same edge, dealt out differently, could plausibly have produced a -38% drawdown — not as some wild tail event, but as a routine occurrence within the top 5% worst outcomes. A trader who sizes positions or sets daily loss limits around "the -18% I saw in the backtest" is sizing for a result that, statistically, was closer to the lucky end of the distribution.

## Risk of Ruin: The Textbook Formula vs. What Monte Carlo Adds

**Risk of ruin** is the probability that an account falls below some survival threshold (say, 50% of starting capital) if a strategy is run long enough. A classic approximation treats trading like a simplified coin-flip game with fixed bet size and a fixed payoff:

```
Risk of ruin ≈ ((1 - A) / (1 + A)) ^ U
A = win rate - loss rate (edge size)
U = number of fixed bet units capital can absorb before ruin
```

It's a clean formula, but it rests on assumptions that rarely hold in real trading: a fixed 1:1 payoff, constant position size, and complete independence between trades. Actual reward-to-risk ratios are almost never exactly 1:1 (see [Lesson 6](/en/strategies/risk-reward-money-management/)), position size often varies, and trades aren't always independent of each other. Monte Carlo simulation sidesteps these simplifications by working directly from the actual observed distribution of trade outcomes and the position-sizing rules actually in use, rather than forcing the math into the textbook formula's narrow assumptions.

## What Monte Carlo Doesn't Fix

Three limitations are worth being explicit about.

**First, the independence assumption (IID) doesn't always hold.** Trend-following strategies in particular often show autocorrelation, where one trade's outcome is statistically linked to the conditions around the next. Simple shuffling can understate real tail risk in that case; a **block bootstrap**, which resamples chunks of consecutive trades rather than single trades, is often a more realistic alternative for strategies like these.

**Second, garbage in, garbage out still applies.** If the underlying backtest already suffers from look-ahead bias or overfitting, resampling that flawed trade list — however many times — just reproduces the same distortion in a different order. Monte Carlo simulation doesn't validate a backtest; it assumes a trustworthy backtest already exists and shows the range of outcomes that edge could plausibly produce. Checking for overfitting with [walk-forward analysis](/en/strategies/walk-forward-analysis-overfitting/) first is the right order of operations.

**Third, real-world costs — commissions, slippage, execution delay — only show up in the simulation if they were already baked into the original trade data.** The resampling process itself adds nothing on that front.

## A Practical Checklist

1. Work from at least 30-50 trades. Below that, resampling just reshuffles the quirks of a sample too small to say much.
2. Run both shuffling and bootstrap methods and compare the results.
3. Use somewhere between 1,000 and 10,000 simulation runs, scaled to what your platform can compute comfortably — this range is a common convention, not a statistically derived requirement.
4. Look at the 5th-percentile drawdown, not just the median, when setting risk limits.
5. Calculate the probability of breaching a specific threshold (a prop-firm daily or overall loss limit, for example) and size positions with that number in mind, not just the historical best case.
6. Consider a block bootstrap for strategies where trade outcomes are likely autocorrelated, such as trend-following systems.

## FAQ

### How many simulation runs are actually enough?
There's no fixed answer. Many practitioners find 1,000 runs sufficient to see the big picture, while 10,000 tends to produce more stable percentile estimates. A practical approach is to keep increasing the run count until key outputs (like the 5th-percentile drawdown) stop changing meaningfully.

### If the Monte Carlo results look good, does that mean the strategy is safe?
No. Monte Carlo simulation only shows the range of outcomes possible from reordering the trades already in your sample. If that original sample is itself overfit or doesn't represent future market conditions, a favorable Monte Carlo result says nothing about live performance.

### Can this be done with a small sample, like 20 trades?
Technically yes, but the results deserve extra caution. With a small sample, resampling mostly just restates the sample's own quirks in different orders rather than revealing a statistically meaningful distribution — treat the output as a rough variation on a small sample, not a robust statistical estimate.

## Summary

- A backtest's equity curve is only one of many possible paths the same strategy could have produced; the order trades happen in — sequence risk — can change how deep the drawdowns along the way get, even with the same underlying edge.
- Monte Carlo simulation randomly reorders (shuffle) or resamples (bootstrap) historical trades thousands of times to build a distribution of outcomes, from which drawdown ranges and ruin probabilities can be estimated.
- The classic risk-of-ruin formula depends on simplified assumptions like a fixed 1:1 payoff; Monte Carlo simulation works directly from actual trade data instead, making it more useful in practice.
- Autocorrelation between trades, bias already baked into the backtest, and unmodeled trading costs are all limitations Monte Carlo doesn't solve on its own — pairing it with validation steps like [walk-forward analysis](/en/strategies/walk-forward-analysis-overfitting/) matters.
- Treat Monte Carlo output as a risk-management tool for sizing positions and setting loss limits around a realistic worst case, not as a signal generator or a guarantee of future performance.
