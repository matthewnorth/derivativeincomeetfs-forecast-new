# Scorecard

Updated 2026-12-17 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**558** forecasts settled · **519** scored · **39** void (the answer was already public when it was made, so it does not count) · **302** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 501 | 72% | 24% |
| Last 30 days | 424 | 71% | 24% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 149 | 75% | 11% |
| Roundhill | 124 | 68% | 58% |
| GraniteShares | 78 | 82% | 6% |
| REX | 24 | 88% | 12% |
| NEOS | 21 | 33% | 27% |
| Defiance | 20 | 65% | 3% |
| Kurv | 15 | 87% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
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
| range-prov-v1 | 304 | 69% | 28% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 157 | 76% | 22% |

## Cut warnings

Each gives the probability that a fund's next payout is cut by more than 20%. Scored by Brier score (lower is better) against simply using the historical cut rate.

| | Forecasts | Brier | vs the historical cut rate | Warned (≥12%) | Of those, cut | Cut rate overall |
| --- | --- | --- | --- | --- | --- | --- |
| All time | 18 | 0.054 | too few to judge | 3 | 0% | 6% |
| Last 30 days | 10 | 0.094 | too few to judge | 2 | 0% | 10% |

Too few to judge yet: 18 warnings settled and 1 cuts among them. The comparison with the historical cut rate is shown once 30 have settled and at least one fund has been cut.

## Latest misses

| Settled | Fund | Forecast range | Actual |
| --- | --- | --- | --- |
| 2026-12-17 | XOMO | $0.0439–$0.0543 | $0.0357 below |
| 2026-12-17 | SPYI | $0.4955–$0.5261 | $0.4866 below |
| 2026-12-17 | BTCI | $0.5163–$0.5548 | $0.3878 below |
| 2026-12-17 | NVDW | $0.1376–$0.4818 | $0.1333 below |
| 2026-12-17 | IWMI | $0.5475–$0.5813 | $0.5457 below |
| 2026-12-16 | QQQI | $0.5622–$0.597 | $0.5566 below |
| 2026-12-16 | NEHI | $0.5214–$0.5791 | $0.4428 below |
| 2026-12-16 | IAUI | $0.4335–$0.4604 | $0.4233 below |
| 2026-12-16 | PLA | $0.3753–$0.4587 | $0.492 above |
| 2026-12-16 | NVIT | $0.1475–$0.1803 | $0.1393 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
