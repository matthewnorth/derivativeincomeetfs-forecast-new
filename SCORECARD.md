# Scorecard

Updated 2026-12-14 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**422** forecasts settled · **385** scored · **37** void (the answer was already public when it was made, so it does not count) · **265** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 372 | 70% | 26% |
| Last 30 days | 341 | 70% | 26% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 116 | 76% | 11% |
| Roundhill | 98 | 63% | 60% |
| GraniteShares | 58 | 88% | 3% |
| REX | 18 | 83% | 13% |
| NEOS | 12 | 33% | 39% |
| Defiance | 12 | 58% | 3% |
| Amplify | 10 | 30% | 34% |
| Kurv | 9 | 78% | 7% |
| First Trust | 6 | 83% | 20% |
| Grayscale | 6 | 50% | 85% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| State Street | 2 | 100% | 13% |
| VistaShares | 2 | 0% | 8% |
| TappAlpha | 2 | 50% | 9% |
| Invesco | 2 | 50% | 11% |
| ca | 2 | 100% | 1% |
| Main Management | 1 | 100% | 1% |
| KraneShares | 1 | 0% | 79% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |
| ProShares | 1 | 100% | 10% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 213 | 66% | 30% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 119 | 76% | 24% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 13 | 0.004 | too few to judge | 1 | 0% | 0% |
| Last 30 days | 5 | 0.003 | too few to judge | 0 | – | 0% |

Too few to judge yet: 13 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-14 | XYZY | $0.209–$0.3068 | $0.1665 below |
| 2026-12-14 | MSTY | $0.0912–$0.1278 | $0.0841 below |
| 2026-12-14 | MARO | $0.0256–$0.0314 | $0.0204 below |
| 2026-12-14 | AIYY | $0.036–$0.0487 | $0.0326 below |
| 2026-12-14 | GMEY | $0.1785–$0.2375 | $0.153 below |
| 2026-12-09 | CSHI | $0.1994–$0.2117 | $0.1582 below |
| 2026-12-09 | TLTI | $0.2147–$0.2299 | $0.0497 below |
| 2026-12-09 | BNDI | $0.2108–$0.2238 | $0.1542 below |
| 2026-12-09 | TOPW | $0.0661–$0.1531 | $0.2768 above |
| 2026-12-08 | MSST | $0.0719–$0.0903 | $0.071 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
