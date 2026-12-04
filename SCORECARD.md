# Scorecard

Updated 2026-12-04 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**183** forecasts settled · **162** scored · **21** void (the answer was already public when it was made, so it does not count) · **256** still open · 5 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 151 | 70% | 21% |
| Last 30 days | 151 | 70% | 21% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 50 | 66% | 39% |
| GraniteShares | 37 | 84% | 4% |
| YieldMax | 28 | 75% | 10% |
| REX | 9 | 78% | 14% |
| NEOS | 8 | 38% | 7% |
| Defiance | 6 | 33% | 5% |
| Kurv | 5 | 60% | 8% |
| Grayscale | 4 | 50% | 104% |
| Global X | 2 | 100% | 8% |
| First Trust | 1 | 100% | 0% |
| Amplify | 1 | 0% | 42% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 61 | 62% | 34% |
| range-v1 | 32 | 69% | 10% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 54 | 76% | 13% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 11 | 0.004 | too few to judge | 1 | 0% | 0% |
| Last 30 days | 11 | 0.004 | too few to judge | 1 | 0% | 0% |

Too few to judge yet: 11 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-04 | CRCO | $0.1201–$0.1467 | $0.1132 below |
| 2026-12-03 | BRKC | $0.1783–$0.2413 | $0.2503 above |
| 2026-12-03 | BITY | $0.4187–$0.5712 | $0.3758 below |
| 2026-12-03 | BABO | $0.0344–$0.0542 | $0.0314 below |
| 2026-12-03 | AMZY | $0.0607–$0.0989 | $0.1006 above |
| 2026-12-01 | IWMY | $0.092–$0.0977 | $0.0909 below |
| 2026-11-30 | QQQH | $0.3924–$0.4444 | $0.3668 below |
| 2026-11-26 | SEMY | $0.1285–$0.1389 | $0.125 below |
| 2026-11-26 | PLYY | $0.078–$0.0837 | $0.078 below |
| 2026-11-25 | HMYY | $0.0688–$0.0736 | $0.068 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
