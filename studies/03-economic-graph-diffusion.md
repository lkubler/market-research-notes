# 3. Diffusion on an economic graph

*July 2026 · status: closed, fail at the outcome stage*

## Hypothesis

News reaches economically connected companies gradually, and limited attention makes that spread slow enough to trade. When one company is repriced by a shock, its close economic peers that have not yet reacted should drift in the same direction over the following weeks.

This is reaction-diffusion again, but with two changes compared to study 2: the network is built from what companies do, not from their returns, and the object of interest is propagation over time, not a static pattern.

Related academic work: Cohen & Frazzini on economic links, Da, Gurun & Warachka on gradual information ("frog in the pan").

## Stage 1: does the network have structure?

- **Graph:** the 2,000 most liquid US stocks, business descriptions embedded with a local sentence-embedding model, linked to their 10 mutual nearest neighbours.
- **Bar (frozen):** community structure with a z-score of at least 5 against a degree-preserving null, and communities of theme size (median between 5 and 100 stocks, largest under 25% of the graph).

**Pass.** Modularity 0.736 against 0.384 ± 0.005 for the null (z = 71). 30 communities with a median size of 58. They are recognisable themes, such as regional banks, semiconductors, biotech and AI infrastructure, and several cross sector lines. The same pipeline on sector codes falls apart into 992 fragments.

## Stage 2: is there a population to trade?

- **Impulse:** a daily move of at least 8% on at least twice the usual dollar volume.
- **Laggard:** one of the 10 nearest economic peers that has moved less than 3% over the previous 10 days.
- **Bars:** at least 500 impulses, most with priced peers, at least 30% with a laggard.

**Pass.** 14,105 impulses in the discovery period. 88% leave at least one laggard. On average 42% of peers had already moved with the shock and the rest had not, which is the partial spread the hypothesis needs.

## Stage 3: do laggards drift?

- **Outcome:** a laggard's 20-day return in the direction of the shock, minus the return of random stocks from the same community that are not direct peers. This controls for theme momentum and survivorship.
- **Bar:** at least +40 bps over 20 days, p < 0.05 with errors clustered by date.
- **Split:** discovery up to end of 2024; holdout 2025 to mid-2026, sealed.

**Fail.** −1.1 bps, p = 0.89. Laggards drifted less than the peers that had already moved (+1.6 bps against +10.4 bps). Continuation went to the names already participating, not to the ones that had not reacted yet. The holdout was never opened.

## What it means

The network was right this time, and the population was real, but connected laggards do not drift at a 20-day horizon in liquid US stocks. Passing the structural gates was necessary, not sufficient, and this was flagged at each step.

## What carried over

The economic similarity graph itself, and a five-year split-adjusted daily panel with the impulse and peer machinery.
