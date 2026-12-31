# Scorecard

Updated 2026-12-31 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**804** forecasts settled · **763** scored · **41** void (the answer was already public when it was made, so it does not count) · **273** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 735 | 71% | 22% |
| Last 30 days | 595 | 70% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 235 | 70% | 14% |
| Roundhill | 168 | 71% | 51% |
| GraniteShares | 106 | 80% | 5% |
| REX | 36 | 78% | 11% |
| Defiance | 33 | 58% | 6% |
| Amplify | 29 | 62% | 21% |
| NEOS | 24 | 33% | 24% |
| Kurv | 16 | 88% | 5% |
| First Trust | 13 | 77% | 22% |
| State Street | 13 | 100% | 20% |
| Grayscale | 9 | 67% | 61% |
| ProShares | 9 | 78% | 31% |
| Simplify | 5 | 100% | 4% |
| VistaShares | 4 | 25% | 6% |
| TappAlpha | 4 | 50% | 7% |
| Invesco | 4 | 25% | 26% |
| ca | 4 | 100% | 0% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| Main Management | 2 | 100% | 2% |
| Columbia | 2 | 100% | 4% |
| NestYield | 2 | 0% | 50% |
| KraneShares | 1 | 0% | 79% |
| Fidelity | 1 | 100% | 10% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| mp | 1 | 100% | 25% |
| ak | 1 | 100% | 43% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 469 | 69% | 25% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 226 | 74% | 18% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 28 | 0.037 | too few to judge | 5 | 0% | 4% |
| Last 30 days | 19 | 0.052 | too few to judge | 4 | 0% | 5% |

Too few to judge yet: 28 warnings settled and 1 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-31 | USOY | $0.0477–$0.0514 | $0.2811 above |
| 2026-12-30 | TSLW | $0.0196–$0.0785 | $0.1931 above |
| 2026-12-30 | NVDW | $0.0563–$0.1911 | $0.2562 above |
| 2026-12-30 | HAKY | $0.316–$0.4373 | $0.4529 above |
| 2026-12-30 | NDIV | $0.2556–$0.3579 | $0.4163 above |
| 2026-12-30 | TSYY | $0.1459–$0.1588 | $0.1604 above |
| 2026-12-30 | ACYQ | $0.3611–$0.4413 | $0.2186 below |
| 2026-12-30 | ARMW | $0.105–$0.4201 | $0.4253 above |
| 2026-12-30 | COWS | $0.0464–$0.113 | $0.0365 below |
| 2026-12-29 | SOFR | $0.3162–$0.3358 | $0.3362 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
