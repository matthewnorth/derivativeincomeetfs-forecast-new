# Scorecard

Updated 2026-12-21 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**604** forecasts settled · **564** scored · **40** void (the answer was already public when it was made, so it does not count) · **273** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 543 | 72% | 24% |
| Last 30 days | 431 | 71% | 25% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 181 | 75% | 12% |
| Roundhill | 132 | 68% | 57% |
| GraniteShares | 79 | 81% | 6% |
| REX | 24 | 88% | 12% |
| NEOS | 21 | 33% | 27% |
| Defiance | 20 | 65% | 3% |
| Kurv | 15 | 87% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
| Grayscale | 8 | 63% | 68% |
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
| range-prov-v1 | 339 | 69% | 27% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 164 | 76% | 21% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 21 | 0.047 | too few to judge | 4 | 0% | 5% |
| Last 30 days | 12 | 0.079 | too few to judge | 3 | 0% | 8% |

Too few to judge yet: 21 warnings settled and 1 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-22 | WEEK | $0.0726–$0.0771 | $0.0774 above |
| 2026-12-22 | PLYY | $0.0737–$0.0786 | $0.079 above |
| 2026-12-22 | MSFW | $0.038–$0.1051 | $0.1625 above |
| 2026-12-18 | GMEY | $0.1313–$0.1747 | $0.1224 below |
| 2026-12-17 | TSMY | $0.0731–$0.0893 | $0.0714 below |
| 2026-12-17 | HIYY | $0.0648–$0.0928 | $0.0489 below |
| 2026-12-17 | CRCO | $0.0828–$0.1042 | $0.0786 below |
| 2026-12-17 | RDYY | $0.0911–$0.1141 | $0.0854 below |
| 2026-12-17 | OARK | $0.1566–$0.1992 | $0.1509 below |
| 2026-12-17 | MARO | $0.018–$0.0228 | $0.023 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
