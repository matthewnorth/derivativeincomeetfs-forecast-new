# Scorecard

Updated 2026-12-24 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**711** forecasts settled · **671** scored · **40** void (the answer was already public when it was made, so it does not count) · **272** still open · 7 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 643 | 70% | 23% |
| Last 30 days | 521 | 69% | 23% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| YieldMax | 233 | 70% | 13% |
| Roundhill | 145 | 70% | 56% |
| GraniteShares | 92 | 79% | 6% |
| REX | 30 | 77% | 11% |
| NEOS | 24 | 33% | 24% |
| Defiance | 24 | 54% | 4% |
| Kurv | 15 | 87% | 5% |
| First Trust | 12 | 83% | 17% |
| State Street | 11 | 100% | 19% |
| Amplify | 10 | 30% | 34% |
| Grayscale | 9 | 67% | 61% |
| Simplify | 5 | 100% | 4% |
| TappAlpha | 4 | 50% | 7% |
| VistaShares | 3 | 33% | 6% |
| Westwood | 3 | 67% | 2% |
| iShares | 3 | 33% | 35% |
| ProShares | 3 | 67% | 29% |
| ca | 3 | 100% | 0% |
| JPMorgan | 2 | 50% | 16% |
| Global X | 2 | 100% | 8% |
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
| range-prov-v1 | 410 | 68% | 26% |
| range-v1 | 36 | 69% | 11% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 193 | 74% | 19% |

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
| 2026-12-24 | TSMY | $0.0643–$0.0785 | $0.1201 above |
| 2026-12-24 | OARK | $0.1328–$0.169 | $0.3228 above |
| 2026-12-24 | MSFO | $0.0404–$0.0558 | $0.0582 above |
| 2026-12-24 | GOOY | $0.0454–$0.0558 | $0.0689 above |
| 2026-12-24 | YSPC | $0.3903–$0.4771 | $0.6297 above |
| 2026-12-24 | XYZY | $0.1007–$0.1739 | $0.18 above |
| 2026-12-24 | SNOY | $0.0645–$0.1085 | $0.1216 above |
| 2026-12-24 | HIYY | $0.0402–$0.0576 | $0.072 above |
| 2026-12-24 | FIAT | $0.3063–$0.4515 | $0.2488 below |
| 2026-12-24 | CRSH | $0.1593–$0.1947 | $0.1367 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
