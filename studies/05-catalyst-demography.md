# 5. Catalyst demography

*July 2026 · status: closed, fail*

## Hypothesis

My trading system uses a language model to label why stocks are moving: fresh company news, stale news, sector sympathy, no news at all. Over a year that produced about 13,000 labelled decisions.

Read as a daily census, those labels might describe the market's information regime. On days with many fresh, company-specific catalysts, single-stock momentum should work. On days dominated by sympathy moves and stale news, it should break. Institutional regime measures are built from price correlations; a regime measure built from language about causes would be new information.

## Setup

- **Feature:** each day's share of movers with fresh, company-specific news, from the validator's labels. The labels were used as they were, the prompt was not changed.
- **Outcomes:** next-day continuation of qualifying movers, and next-day cross-sectional dispersion.
- **Control:** a correlation-based market state measure in the same regression, so the language feature has to add something beyond it.
- **Split:** discovery up to end of 2025; first half of 2026 as a sealed holdout.

## Pre-registered bars

Both primaries had a frozen effect size and significance bar, tested with Newey-West errors on a day-level frame.

## Result

**Fail on both.**

- Fresh-news share → next-day continuation: −47.2 bps per standard deviation, p = 0.24, n = 110 days. Not significant, and the wrong sign: catalyst-rich days were followed by worse continuation.
- Fresh-news share → next-day dispersion: coefficient 0.017, p = 0.84. Nothing.

The holdout was never opened.

## Side observation

Not a finding: six secondary measures were tested and this one does not survive a multiplicity correction.

Busy days with many short-side movers were followed by weaker continuation the next day: short share −115 bps per standard deviation (p = 0.013), number of movers −88 bps (p = 0.043). This points to the "factor regime" half of the hypothesis, driven by how busy the census is rather than by its composition. Because the holdout is still unopened, a future study can pre-register this as its single primary and test it once.

## What it means

Getting new data in, here language about causes instead of more transformations of price, was necessary but not enough. Earlier attempts that only re-processed price data had all failed; this was the first test of a genuinely different data channel, and it failed too.
