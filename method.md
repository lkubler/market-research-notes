# Method

The same process for every study. It exists because the easiest person to fool is yourself, and markets give you endless chances to find a pattern in noise.

## 1. Freeze before you look

Before any outcome is computed, a spec is written and frozen: hypothesis, data, universe, endpoint, pass bar, and what happens on a pass or a fail. Changes after freezing are allowed only as labelled amendments, made before outcome data is touched, and never to flip a verdict.

Recon is allowed before the freeze, but only on things that are not outcomes: data coverage, schemas, whether a feature can be computed at all.

## 2. Validate the detector first

A negative result only means something if the detector could have found a positive one. So every new piece of measurement code is run on synthetic data first:

- a **negative world** with no effect but all the usual confounds, which must fail
- a **positive world** with the effect planted at a realistic strength, which must pass

In study 4 this caught six design flaws before any real data was used. One of them would have made the test impossible to pass even for a perfect signal.

## 3. Nulls that keep the boring explanations

Most apparent structure in markets is market beta, volatility clustering, sector membership or estimation noise. Null models are built to keep all of those and remove only the specific effect being tested. If the real data does not beat that null, the effect is not there.

Examples: rewiring a graph while keeping each node's degree; flipping the sign of a stock's residual return per day, which keeps its beta and volatility pattern but destroys any link between the two; permuting labels across stocks within a day.

## 4. Discovery, then holdout

Data is split by time. The discovery period is used first. The holdout stays unopened until discovery passes, and then it is opened once. Several studies here never opened their holdout because discovery already failed, which keeps it clean for a future, separately pre-registered test.

## 5. One shot

If the primary endpoint fails, the study closes. No new thresholds, horizons, baselines or subsets to rescue it. Secondary results are reported as labelled side observations and cannot change the verdict.

## 6. Materiality, not just significance

With large samples a tiny effect becomes statistically significant. Pass bars therefore require both a p-value and a minimum effect size that would matter for trading.

## 7. A statistical pass is not a trade

Even a full pass leads to more gates before money is involved: a survivorship-safe rebuild of the universe, and an estimate of spreads, borrow costs and capacity.

## Mistakes I caught along the way

Some of the most useful lessons came from catching my own errors:

- reading a persistence statistic on overlapping windows, which inflates it; the honest read uses only non-overlapping windows
- treating several analyses as independent confirmation when they shared the same source of estimation noise
- confusing "effective rank is low" with "rank is literally low", which leads to the wrong fix
