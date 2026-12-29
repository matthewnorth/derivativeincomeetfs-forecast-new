# Scorecard

Updated 2026-12-29 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**749** forecasts settled · **709** scored · **40** void (the answer was already public when it was made, so it does not count) · **273** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 681 | 70% | 23% |
| Last 30 days | 544 | 69% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 235 | 70% | 14% |
| Roundhill | 156 | 71% | 53% |
| GraniteShares | 100 | 80% | 6% |
| REX | 30 | 77% | 11% |
| Defiance | 27 | 52% | 4% |
| NEOS | 24 | 33% | 24% |
| Kurv | 16 | 88% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
| Grayscale | 9 | 67% | 61% |
| ProShares | 8 | 75% | 33% |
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

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 432 | 68% | 26% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 209 | 74% | 18% |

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
| 2026-12-29 | MAAY | $0.052–$0.0558 | $0.046 below |
| 2026-12-29 | GOOW | $0.0873–$0.3492 | $0.4201 above |
| 2026-12-29 | AMDW | $0.2317–$0.9269 | $1.1756 above |
| 2026-12-28 | EGGY | $0.4618–$0.5847 | $0.6 above |
| 2026-12-25 | ITWO | $0.1264–$0.3233 | $1.027 above |
| 2026-12-25 | PBP | $0.15–$0.2007 | $0.705 above |
| 2026-12-25 | QQA | $0.3825–$0.4316 | $0.447 above |
| 2026-12-24 | TPRY | $0.1715–$0.203 | $0.2031 above |
| 2026-12-24 | RDYY | $0.0695–$0.1013 | $0.1718 above |
| 2026-12-24 | DIPS | $0.4977–$0.9583 | $0.3914 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
