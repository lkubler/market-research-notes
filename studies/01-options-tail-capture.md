# 1. Capturing the right tail with options

*July – December 2026 · paper trading · status: closed, fail*

## Question

My intraday system's results come almost entirely from a few large winners; the rest roughly breaks even. The way it enters stocks also cuts off some of those winners: it waits for confirmation, uses limit orders that sometimes do not fill, and skips moves that are already too extended.

Can buying an option at the moment a signal is detected capture that right tail instead? An option caps the loss at the premium, leaves the upside open, and needs no entry confirmation. Puts would also make short signals tradeable that the broker could not short.

## Setup

- **Population:** every signal the system validated during trading hours, long and short, with no further filter. Entry timing states were recorded as covariates, not used as filters.
- **Instrument:** at-the-money call for longs, put for shorts, nearest expiry with at least one trading day left.
- **Execution:** paper account, buying at the ask and selling at the bid, so the full spread is charged both ways.
- **Exit:** same-day, at the system's normal exit time. No stop and no take-profit, because the premium is already the stop and a take-profit would cap the tail the test is about.
- **Size:** fixed premium per signal; very expensive contracts skipped and logged.

## Pre-registered bars

- **Primary:** mean net return on premium across all trades, after spreads. Pass = mean above zero with bootstrap p < 0.05.
- **Sample:** at least 40 trades.
- **Early stop:** at 25 trades, stop if the mean is below −20% and no trade has returned more than +100%.
- The median was expected to be negative. No median-based rescue.

What would kill it, declared up front: option spreads on small and mid caps eating the tail; implied volatility already pricing the move by the time of detection; decay on the many signals that go nowhere.

## Result

**Fail.** n = 60, mean net return on premium **−24.8%**, 95% CI [−33.9%, −15.2%]. Robust across every sensitivity check. A separate put arm for fading opening gaps had already failed earlier.

## What it means

Buying options at detection does not capture the tail profitably. By the time a move is detected, the spread and the repriced volatility cost more than the occasional large winner returns. The idea is closed; it would only be revisited with a structurally different instrument, such as spreads instead of single options.

It never touched real money. That is the point of running it on paper with fixed bars first.
