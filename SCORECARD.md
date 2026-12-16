# Scorecard

Updated 2026-12-16 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**524** forecasts settled · **485** scored · **39** void (the answer was already public when it was made, so it does not count) · **259** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 471 | 72% | 25% |
| Last 30 days | 395 | 71% | 25% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 138 | 75% | 11% |
| Roundhill | 121 | 68% | 59% |
| GraniteShares | 77 | 83% | 6% |
| REX | 24 | 88% | 12% |
| Defiance | 18 | 61% | 4% |
| Kurv | 15 | 87% | 5% |
| NEOS | 12 | 33% | 39% |
| First Trust | 10 | 80% | 20% |
| Amplify | 10 | 30% | 34% |
| State Street | 9 | 100% | 20% |
| Grayscale | 7 | 57% | 76% |
| Westwood | 3 | 67% | 2% |
| TappAlpha | 3 | 33% | 7% |
| iShares | 3 | 33% | 35% |
| ProShares | 3 | 67% | 29% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
| Columbia | 2 | 100% | 4% |
| Invesco | 2 | 50% | 11% |
| ca | 2 | 100% | 1% |
| Main Management | 1 | 100% | 1% |
| KraneShares | 1 | 0% | 79% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 281 | 69% | 29% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 150 | 77% | 22% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 14 | 0.005 | too few to judge | 2 | 0% | 0% |
| Last 30 days | 6 | 0.005 | too few to judge | 1 | 0% | 0% |

Too few to judge yet: 14 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-16 | WDTE | $0.1442–$0.1532 | $0.1404 below |
| 2026-12-16 | TEST | $0.1776–$0.217 | $0.1687 below |
| 2026-12-16 | TSYY | $0.1444–$0.1566 | $0.157 above |
| 2026-12-16 | COIW | $0.0371–$0.1039 | $0.0332 below |
| 2026-12-16 | AAPW | $0.1645–$0.4688 | $0.1384 below |
| 2026-12-16 | EIPI | $0.1212–$0.1288 | $0.6896 above |
| 2026-12-15 | MSR | $0.4905–$0.5995 | $0.218 below |
| 2026-12-15 | APLY | $0.0555–$0.086 | $0.0519 below |
| 2026-12-15 | CRSH | $0.1296–$0.1584 | $0.1621 above |
| 2026-12-15 | SCA | $0.7083–$0.8657 | $0.43 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
