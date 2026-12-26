# Scorecard

Updated 2026-12-26 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**724** forecasts settled · **684** scored · **40** void (the answer was already public when it was made, so it does not count) · **271** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 656 | 69% | 23% |
| Last 30 days | 525 | 69% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 235 | 70% | 14% |
| Roundhill | 146 | 70% | 55% |
| GraniteShares | 92 | 79% | 6% |
| REX | 30 | 77% | 11% |
| Defiance | 26 | 50% | 4% |
| NEOS | 24 | 33% | 24% |
| Kurv | 15 | 87% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
| Grayscale | 9 | 67% | 61% |
| Simplify | 5 | 100% | 4% |
| VistaShares | 4 | 25% | 6% |
| TappAlpha | 4 | 50% | 7% |
| Invesco | 4 | 25% | 26% |
| ProShares | 4 | 50% | 42% |
| ca | 4 | 100% | 0% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| Main Management | 2 | 100% | 2% |
| Columbia | 2 | 100% | 4% |
| KraneShares | 1 | 0% | 79% |
| Fidelity | 1 | 100% | 10% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |
| mp | 1 | 100% | 25% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 419 | 67% | 26% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 197 | 73% | 19% |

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
| 2026-12-25 | ITWO | $0.1264–$0.3233 | $1.027 above |
| 2026-12-25 | PBP | $0.15–$0.2007 | $0.705 above |
| 2026-12-25 | QQA | $0.3825–$0.4316 | $0.447 above |
| 2026-12-24 | TPRY | $0.1715–$0.203 | $0.2031 above |
| 2026-12-24 | RDYY | $0.0695–$0.1013 | $0.1718 above |
| 2026-12-24 | DIPS | $0.4977–$0.9583 | $0.3914 below |
| 2026-12-24 | USOY | $0.0405–$0.0474 | $0.049 above |
| 2026-12-24 | GOLI | $0.0389–$0.0436 | $0.0487 above |
| 2026-12-24 | TSMY | $0.0643–$0.0785 | $0.1201 above |
| 2026-12-24 | OARK | $0.1328–$0.169 | $0.3228 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
