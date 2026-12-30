# 2. Turing patterns in equity sectors

*July 2026 · status: closed, fail*

## Background

Alan Turing showed in 1952 how two interacting substances can produce stable spatial patterns from a uniform start: a slow, short-range **activator** that reinforces itself, and a fast, long-range **inhibitor** that suppresses it. The result is spots and stripes at a preferred spacing. It explains patterns on animal coats and in chemical reactions.

On a network instead of a surface, the same idea becomes: the two fields concentrate their energy in a band of intermediate graph-Laplacian eigenvalues, and they are coherent with each other in that band.

## Hypothesis

An equity sector behaves like such a medium. Price relative strength is the activator, realized volatility the inhibitor. Together they form a pattern of "hot" and "cold" groups of stocks at a preferred scale, and deviations from that pattern are tradeable.

To avoid circular reasoning, the network itself is built from a separate channel (volume coupling, measured as transfer entropy between trading volumes), while both fields come from price.

## Setup and path

1. **Power analysis first.** The detector was run on synthetic data with a planted Turing band. At about 35 stocks it needs a signal-to-noise ratio of about 2; at 150 stocks it detects down to about 0.5.
2. **Does the network stand still?** On intraday data the coupling matrix decorrelates almost completely within one non-overlapping window. A shuffle test showed a faint real structure underneath, about 12 times below what a stable medium would need.
3. **Alternative network from ETF co-membership.** Spectrally degenerate: 80% of eigenvalues bunched at one value. One sector does not offer enough independent baskets.
4. **Removing the market factor.** Every network collapsed onto the same dominant mode: everything moves with the market. Subtracting that mode and keeping the residual couplings raised the effective rank from 6.4 to 21.7 out of 40. This was the first network with usable structure.
5. **The actual test** on that cleaned network, against a label-permutation null and a graph-rewiring null. The detector was confirmed again on a planted pattern first.

## Pre-registered bars

Pass requires activator energy concentrated at intermediate scale above the rewiring null, and activator–inhibitor coherence above its null, in the two sectors chosen in advance (biotech, semiconductors) with either of the two pre-declared inhibitors.

## Result

**Fail in all four cells.**

| Sector | Inhibitor | Concentration | Null p95 | Coherence | Null p95 |
|---|---|---|---|---|---|
| Biotech | realized volatility | 0.147 | 0.168 | 0.457 | 0.485 |
| Biotech | volume churn | 0.147 | 0.168 | 0.445 | 0.414 |
| Semis | realized volatility | 0.171 | 0.187 | 0.466 | 0.480 |
| Semis | volume churn | 0.171 | 0.187 | 0.399 | 0.423 |

The activator's energy sits at the finest, stock-by-stock scale (about 87% of the band), not at an intermediate one, and below what a randomly rewired graph produces. Because this depends only on the activator, no choice of inhibitor could rescue it.

## What it means

After removing the market, the remaining cross-section of relative strength and volatility is idiosyncratic. Stocks do their own thing instead of forming groups at a preferred scale, which is exactly the condition under which no Turing pattern exists.

Two follow-ups on other priced systems (electricity nodal prices, DeFi pegged-asset networks) failed for the same structural reason: priced systems are dominated by a few factors.

## Not tested

The test ran on daily data and a survivorship-biased universe of about 40 stocks. The thesis itself predicts a faster, intraday medium, and a survivorship-safe universe of about 150 would have more power. That branch stays open but is a long shot, and chasing it after a clean negative would be fishing.

## What carried over

The market-factor removal, the validated detector, and the observation that turned the program around: if priced systems concentrate structure into a few modes, the right physics is synchronization rather than pattern formation. That led to study 4.
