# Scorecard

Updated 2026-12-23 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**676** forecasts settled · **636** scored · **40** void (the answer was already public when it was made, so it does not count) · **305** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 611 | 71% | 23% |
| Last 30 days | 495 | 71% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 210 | 72% | 13% |
| Roundhill | 142 | 70% | 54% |
| GraniteShares | 92 | 79% | 6% |
| REX | 29 | 79% | 11% |
| NEOS | 24 | 33% | 24% |
| Defiance | 22 | 59% | 4% |
| Kurv | 15 | 87% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
| Grayscale | 9 | 67% | 61% |
| TappAlpha | 4 | 50% | 7% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| ProShares | 3 | 67% | 29% |
| ca | 3 | 100% | 0% |
| Simplify | 3 | 100% | 4% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
| VistaShares | 2 | 0% | 8% |
| Columbia | 2 | 100% | 4% |
| Invesco | 2 | 50% | 11% |
| Main Management | 1 | 100% | 1% |
| KraneShares | 1 | 0% | 79% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Cullen | 1 | 100% | 12% |
| NestYield | 1 | 0% | 89% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 383 | 69% | 26% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 188 | 74% | 19% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 25 | 0.041 | too few to judge | 5 | 0% | 4% |
| Last 30 days | 16 | 0.061 | too few to judge | 4 | 0% | 6% |

Too few to judge yet: 25 warnings settled and 1 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-23 | XOMO | $0.0319–$0.0395 | $0.048 above |
| 2026-12-23 | TSLY | $0.1296–$0.1979 | $0.2287 above |
| 2026-12-23 | SMCY | $0.0263–$0.0353 | $0.0492 above |
| 2026-12-23 | PLTY | $0.2154–$0.3794 | $0.6593 above |
| 2026-12-23 | NVDY | $0.0485–$0.0911 | $0.0977 above |
| 2026-12-23 | HOOY | $0.1681–$0.2285 | $0.2765 above |
| 2026-12-23 | GDXY | $0.0495–$0.0747 | $0.0855 above |
| 2026-12-23 | FBY | $0.0527–$0.0727 | $0.1195 above |
| 2026-12-23 | DRAY | $0.0579–$0.0725 | $0.0943 above |
| 2026-12-23 | CVNY | $0.1818–$0.279 | $0.3125 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
