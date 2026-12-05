# Scorecard

Updated 2026-12-04 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**265** forecasts settled · **244** scored · **21** void (the answer was already public when it was made, so it does not count) · **299** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 232 | 71% | 25% |
| Last 30 days | 232 | 71% | 25% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 71 | 68% | 56% |
| YieldMax | 58 | 76% | 11% |
| GraniteShares | 46 | 87% | 4% |
| REX | 12 | 75% | 15% |
| NEOS | 8 | 38% | 7% |
| Defiance | 7 | 43% | 4% |
| Amplify | 6 | 33% | 30% |
| Kurv | 5 | 60% | 8% |
| First Trust | 4 | 75% | 27% |
| Grayscale | 4 | 50% | 104% |
| Global X | 2 | 100% | 8% |
| Westwood | 2 | 50% | 3% |
| JPMorgan | 1 | 100% | 15% |
| VistaShares | 1 | 0% | 13% |
| Hartford | 1 | 100% | 3% |
| Invesco | 1 | 100% | 7% |
| T. Rowe Price | 1 | 0% | 36% |
| iShares | 1 | 0% | 47% |
| ca | 1 | 100% | 1% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 116 | 65% | 35% |
| range-v1 | 33 | 70% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 79 | 78% | 19% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 12 | 0.004 | too few to judge | 1 | 0% | 0% |
| Last 30 days | 12 | 0.004 | too few to judge | 1 | 0% | 0% |

Too few to judge yet: 12 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-05 | BALI | $0.1336–$0.2673 | $0.3489 above |
| 2026-12-05 | AMDY | $0.2895–$0.4211 | $0.4258 above |
| 2026-12-05 | SLVY | $0.086–$0.1236 | $0.0544 below |
| 2026-12-04 | UNHW | $0.2277–$0.7877 | $0.0977 below |
| 2026-12-04 | METW | $0.1034–$0.4137 | $0.0636 below |
| 2026-12-04 | AMDW | $0.584–$2.049 | $0.3078 below |
| 2026-12-04 | WMTI | $0.0723–$0.1872 | $0.2852 above |
| 2026-12-04 | TSYW | $0.0845–$0.1703 | $0.0519 below |
| 2026-12-04 | PLTW | $0.0337–$0.1349 | $0.2598 above |
| 2026-12-04 | BABW | $0.1141–$0.4089 | $0.0455 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
