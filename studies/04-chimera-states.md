# 4. Chimera states in the cross-section

*July 2026 · status: structure confirmed, trade question closed*

## Background

In networks of identical coupled oscillators, a strange stable state can appear: one group locks into sync while the rest drifts incoherently. Kuramoto & Battogtokh found it in 2002, and Abrams & Strogatz named it a "chimera" in 2004. The split does not come from differences between the units; it is a property of the coupled dynamics. Membership in each group is long-lived but can move.

## Hypothesis

Stocks are oscillators, the market is the shared mode. A **core** of stocks moves with the market, and a **fringe** is temporarily decoupled from it. If this split is real and dynamic, and not just a sorting by beta, it might carry information about future moves.

Three claims, tested in order:

1. **Existence:** the core/fringe split is not explained by beta, size, sector, volatility and estimation noise.
2. **Dynamics:** fringe membership lasts longer than a memoryless null would produce.
3. **Information:** fringe state predicts future returns or volatility.

## Stage 1: existence

For each stock and each 60-day window: correlation with the market, adjusted for the usual characteristics and with stock fixed effects. The statistic is how stable that adjusted value is across adjacent, non-overlapping windows. 200 null panels keep each stock's beta, the market's volatility clustering and each stock's volatility pattern, and only destroy the link between the stock's residual and the market.

The detector went through a synthetic control battery first, which found **six design flaws** before any real data was used. One example: the original pass bar sat above what a perfect planted signal could reach, so the test could never have passed. It was recalibrated before the real run.

**Pass.** Persistence 0.189 against a null with a median of 0.054 and a maximum of 0.069 across 200 surrogates. 8 of 9 window pairs were positive. The one negative pair fell exactly on the exit from a high-sync market period in early 2025, when the split appears to have been scrambled. A later extension to 2019–2023 confirmed the structure again (0.330, all pairs positive): 7.5 years and five market regimes.

## Stage 2: dynamics

Fringe spells last longer than an autoregressive null. The partition behaves like a metastable state, as chimera theory describes.

## Stage 3: is it tradeable?

Several pre-registered trade expressions, each with its own frozen bar:

- **Lock-in:** do stocks moving from fringe to core outperform? Passed on discovery, then flipped sign on the sealed holdout. A new discovery test on 2020–2021 failed (4 of 7 signs).
- **Fringe volatility:** is the fringe more turbulent? Marginal and the wrong way round: the fringe is dormant, not turbulent.
- **Joining with news:** does an intraday momentum event behave differently on a fringe stock? Long side +7.7 bps (p = 0.88), short side −40.9 bps (p = 0.58), bar was ±50 bps with p < 0.05. Fail.

**Every trade expression failed.**

## What it means

The structure is real and stable across eras. It just does not predict anything tradeable at the horizons tested. Structure without edge.

One cell remains open on purpose: news-validated signals on fringe stocks returned +199 bps against +121 bps on non-fringe (n = 27 against 93). That is far too small to judge (standard error about 160 bps) and is noted for when the sample is 5 to 10 times larger, not as a finding.

## What carried over

The control-battery discipline itself. After this study, every new detector got a synthetic positive and negative world before touching real data.
