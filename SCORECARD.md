# Scorecard

Updated 2026-12-14 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**441** forecasts settled · **403** scored · **38** void (the answer was already public when it was made, so it does not count) · **277** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 389 | 70% | 25% |
| Last 30 days | 358 | 70% | 26% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 125 | 76% | 11% |
| Roundhill | 98 | 63% | 60% |
| GraniteShares | 60 | 85% | 3% |
| REX | 18 | 83% | 13% |
| Defiance | 13 | 62% | 3% |
| NEOS | 12 | 33% | 39% |
| Kurv | 10 | 80% | 7% |
| Amplify | 10 | 30% | 34% |
| First Trust | 7 | 86% | 17% |
| Grayscale | 6 | 50% | 85% |
| State Street | 4 | 100% | 21% |
| Westwood | 3 | 67% | 2% |
| TappAlpha | 3 | 33% | 7% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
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
| range-prov-v1 | 225 | 67% | 29% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 124 | 76% | 23% |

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
| 2026-12-15 | DIPS | $0.4703–$0.7115 | $0.7784 above |
| 2026-12-15 | CONY | $0.1287–$0.1573 | $0.1185 below |
| 2026-12-15 | TLA | $0.3478–$0.3806 | $0.386 above |
| 2026-12-14 | TSPY | $0.2881–$0.3059 | $0.285 below |
| 2026-12-14 | XBTY | $0.0246–$0.0265 | $0.027 above |
| 2026-12-14 | XYZY | $0.209–$0.3068 | $0.1665 below |
| 2026-12-14 | MSTY | $0.0912–$0.1278 | $0.0841 below |
| 2026-12-14 | MARO | $0.0256–$0.0314 | $0.0204 below |
| 2026-12-14 | AIYY | $0.036–$0.0487 | $0.0326 below |
| 2026-12-14 | GMEY | $0.1785–$0.2375 | $0.153 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
