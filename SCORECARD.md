# Scorecard

Updated 2026-12-07 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**335** forecasts settled · **314** scored · **21** void (the answer was already public when it was made, so it does not count) · **229** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 301 | 69% | 28% |
| Last 30 days | 288 | 69% | 28% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 87 | 67% | 63% |
| YieldMax | 79 | 72% | 11% |
| GraniteShares | 52 | 87% | 4% |
| REX | 14 | 79% | 14% |
| Amplify | 10 | 30% | 34% |
| NEOS | 8 | 38% | 7% |
| Defiance | 8 | 50% | 4% |
| Kurv | 8 | 75% | 8% |
| Grayscale | 6 | 50% | 85% |
| First Trust | 5 | 80% | 23% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
| TappAlpha | 2 | 50% | 9% |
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
| range-prov-v1 | 161 | 63% | 35% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 100 | 77% | 23% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 13 | 0.004 | too few to judge | 1 | 0% | 0% |
| Last 30 days | 12 | 0.004 | too few to judge | 1 | 0% | 0% |

Too few to judge yet: 13 warnings settled and 0 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-05 | YMAX | $0.0347–$0.0425 | $0.0481 above |
| 2026-12-05 | QQA | $0.4506–$0.505 | $0.411 below |
| 2026-12-05 | HOOW | $0.0661–$0.4539 | $0.0634 below |
| 2026-12-05 | MRNY | $0.63–$0.8246 | $0.5259 below |
| 2026-12-05 | APLY | $0.0529–$0.0647 | $0.0728 above |
| 2026-12-05 | AVGW | $0.1522–$0.609 | $0.1466 below |
| 2026-12-05 | ARMW | $0.1869–$0.7478 | $0.1306 below |
| 2026-12-05 | MSST | $0.0977–$0.1227 | $0.0776 below |
| 2026-12-05 | YBIT | $0.1289–$0.1575 | $0.1229 below |
| 2026-12-05 | SOLM | $0.1814–$0.2969 | $0.1521 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
