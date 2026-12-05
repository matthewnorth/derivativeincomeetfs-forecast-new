# Scorecard

Updated 2026-12-05 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**296** forecasts settled · **275** scored · **21** void (the answer was already public when it was made, so it does not count) · **268** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 262 | 71% | 24% |
| Last 30 days | 257 | 70% | 25% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 75 | 68% | 55% |
| YieldMax | 68 | 75% | 11% |
| GraniteShares | 49 | 86% | 4% |
| REX | 12 | 75% | 15% |
| NEOS | 8 | 38% | 7% |
| Defiance | 8 | 50% | 4% |
| Amplify | 7 | 29% | 35% |
| Kurv | 5 | 60% | 8% |
| First Trust | 5 | 80% | 23% |
| Grayscale | 5 | 60% | 83% |
| Westwood | 3 | 67% | 2% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
| TappAlpha | 2 | 50% | 9% |
| iShares | 2 | 50% | 29% |
| ca | 2 | 100% | 1% |
| JPMorgan | 1 | 100% | 15% |
| Main Management | 1 | 100% | 1% |
| Hartford | 1 | 100% | 3% |
| Invesco | 1 | 100% | 7% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 138 | 65% | 31% |
| range-v1 | 33 | 70% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 87 | 78% | 20% |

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
| 2026-12-05 | NVIT | $0.1597–$0.1951 | $0.1393 below |
| 2026-12-05 | TSLW | $0.0472–$0.0939 | $0.2151 above |
| 2026-12-05 | HOYY | $0.0511–$0.0552 | $0.049 below |
| 2026-12-05 | XRPM | $0.1914–$0.2589 | $0.1497 below |
| 2026-12-05 | TDAQ | $0.3715–$0.3957 | $0.352 below |
| 2026-12-05 | OMAH | $0.223–$0.2369 | $0.2229 below |
| 2026-12-05 | HOOY | $0.1977–$0.2417 | $0.1973 below |
| 2026-12-05 | GMEY | $0.2331–$0.3101 | $0.2235 below |
| 2026-12-05 | EGGY | $0.9649–$1.1047 | $0.53 below |
| 2026-12-05 | BALI | $0.1336–$0.2673 | $0.3489 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
