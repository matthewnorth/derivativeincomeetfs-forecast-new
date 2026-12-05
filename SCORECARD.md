# Scorecard

Updated 2026-12-05 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**309** forecasts settled · **288** scored · **21** void (the answer was already public when it was made, so it does not count) · **255** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 275 | 70% | 26% |
| Last 30 days | 270 | 70% | 26% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 79 | 67% | 58% |
| YieldMax | 70 | 76% | 11% |
| GraniteShares | 50 | 86% | 4% |
| REX | 13 | 77% | 15% |
| NEOS | 8 | 38% | 7% |
| Defiance | 8 | 50% | 4% |
| Kurv | 7 | 71% | 6% |
| Amplify | 7 | 29% | 35% |
| Grayscale | 6 | 50% | 85% |
| First Trust | 5 | 80% | 23% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
| TappAlpha | 2 | 50% | 9% |
| ca | 2 | 100% | 1% |
| Main Management | 1 | 100% | 1% |
| Hartford | 1 | 100% | 3% |
| Invesco | 1 | 100% | 7% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 145 | 65% | 33% |
| range-v1 | 35 | 69% | 10% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 91 | 78% | 21% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 13 | 0.004 | too few to judge | 1 | 0% | 0% |
| Last 30 days | 13 | 0.004 | too few to judge | 1 | 0% | 0% |

Too few to judge yet: 13 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-05 | ETCO | $0.0646–$0.1155 | $0.049 below |
| 2026-12-05 | BALQ | $0.268–$0.4982 | $0.7354 above |
| 2026-12-05 | JEPQ | $0.484–$0.607 | $0.6404 above |
| 2026-12-05 | UBEW | $0.0976–$0.3259 | $0.0717 below |
| 2026-12-05 | GOOW | $0.2179–$0.6246 | $0.1322 below |
| 2026-12-05 | NVIT | $0.1597–$0.1951 | $0.1393 below |
| 2026-12-05 | TSLW | $0.0472–$0.0939 | $0.2151 above |
| 2026-12-05 | HOYY | $0.0511–$0.0552 | $0.049 below |
| 2026-12-05 | XRPM | $0.1914–$0.2589 | $0.1497 below |
| 2026-12-05 | TDAQ | $0.3715–$0.3957 | $0.352 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
