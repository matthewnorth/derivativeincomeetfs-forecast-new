# Scorecard

Updated 2027-01-01 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**820** forecasts settled · **779** scored · **41** void (the answer was already public when it was made, so it does not count) · **271** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 751 | 70% | 22% |
| Last 30 days | 608 | 70% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 235 | 70% | 14% |
| Roundhill | 169 | 70% | 52% |
| GraniteShares | 108 | 80% | 5% |
| REX | 36 | 78% | 11% |
| Defiance | 34 | 59% | 6% |
| Amplify | 29 | 62% | 21% |
| NEOS | 24 | 33% | 24% |
| Kurv | 16 | 88% | 5% |
| State Street | 15 | 100% | 21% |
| First Trust | 13 | 77% | 22% |
| Grayscale | 10 | 60% | 58% |
| ProShares | 9 | 78% | 31% |
| iShares | 7 | 43% | 37% |
| TappAlpha | 5 | 60% | 5% |
| Simplify | 5 | 100% | 4% |
| JPMorgan | 4 | 75% | 14% |
| VistaShares | 4 | 25% | 6% |
| Invesco | 4 | 25% | 26% |
| ca | 4 | 100% | 0% |
| Westwood | 3 | 67% | 2% |
| Global X | 2 | 100% | 8% |
| Main Management | 2 | 100% | 2% |
| KraneShares | 2 | 0% | 80% |
| Columbia | 2 | 100% | 4% |
| NestYield | 2 | 0% | 50% |
| Fidelity | 1 | 100% | 10% |
| Hartford | 1 | 100% | 3% |
| T. Rowe Price | 1 | 0% | 36% |
| Madison | 1 | 0% | 52% |
| Cullen | 1 | 100% | 12% |
| mp | 1 | 100% | 25% |
| ak | 1 | 100% | 43% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 477 | 69% | 26% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 234 | 74% | 18% |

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
| 2027-01-02 | BALQ | $0.5271–$1.0686 | $0.4285 below |
| 2027-01-01 | BALI | $0.2518–$0.5108 | $0.2084 below |
| 2027-01-01 | CVRD | $0.1832–$0.4913 | $0.629 above |
| 2027-01-01 | XDTE | $0.0996–$0.1865 | $1.5979 above |
| 2027-01-01 | AZYY | $0.0896–$0.0954 | $0.079 below |
| 2027-01-01 | ETCO | $0.0231–$0.052 | $0.062 above |
| 2026-12-31 | KLIP | $0.3505–$0.4027 | $2 above |
| 2026-12-31 | USOY | $0.0477–$0.0514 | $0.2811 above |
| 2026-12-30 | TSLW | $0.0196–$0.0785 | $0.1931 above |
| 2026-12-30 | NVDW | $0.0563–$0.1911 | $0.2562 above |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
