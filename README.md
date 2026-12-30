# market-research-notes

Research I did alongside my intraday trading system ([catalyst-trader](https://github.com/lkubler/catalyst-trader)): what I tested, how, and what came out. Most of it failed. That is the expected outcome of testing ideas properly, and the failures are written up with the same care as anything that worked.

Several of the ideas come from outside finance. Turing patterns, chimera states and reaction-diffusion are models from biology and physics. The question each time was whether the structure they describe shows up in stock markets, and if so, whether it can be traded.

## How the tests are run

Every study follows the same rules, described in [method.md](method.md):

- the hypothesis, data, endpoints and pass bars are written down and frozen before any outcome is computed
- each detector is first checked on synthetic data with a planted signal, so a negative result can be trusted
- results are read against null models that keep the boring explanations (market beta, volatility clustering, sector) and remove only the effect being tested
- data is split into a discovery period and a holdout that stays unopened until discovery passes
- one shot: no retuning of thresholds after seeing the result

## Studies

| # | Study | Borrowed from | Result |
|---|---|---|---|
| 1 | [Capturing the right tail with options](studies/01-options-tail-capture.md) | — | **Fail.** n=60, mean −24.8% on premium |
| 2 | [Turing patterns in equity sectors](studies/02-turing-patterns.md) | Developmental biology | **Fail.** No pattern at a preferred scale |
| 3 | [Diffusion on an economic graph](studies/03-economic-graph-diffusion.md) | Reaction-diffusion, limited attention | **Fail** at the outcome stage, after passing two structural gates |
| 4 | [Chimera states in the cross-section](studies/04-chimera-states.md) | Coupled oscillators | **Structure confirmed, no trade.** Every trade expression failed |
| 5 | [Catalyst demography](studies/05-catalyst-demography.md) | — | **Fail.** One unconfirmed side finding |

Each write-up covers the question, the setup, the pre-registered bars, the result, and what it does and does not rule out.

## What carried over

Even failed studies left things behind that later work uses:

- **Removing the market factor** from an interaction graph turns a degenerate network into one with usable structure (study 2)
- **An economic similarity graph** built from company descriptions, with 30 clean, recognisable themes that cross sector lines (study 3)
- **An effective-rank check** as a cheap first gate: if the data is dominated by a few factors, pattern-based ideas can be dropped in an afternoon (studies 2 and 3)
- **Synthetic control batteries** that caught six design flaws in one detector before it touched real data (study 4)

## Notes

The data comes from Alpaca, Polygon, Finnhub and my own validator logs. Universes are partly survivorship-biased; where that matters, the write-up says so. Code stays private, the write-ups describe what was built.

Studies 1 and 5 are about my own trading system, so they leave out its parameters. Nothing here is investment advice.
