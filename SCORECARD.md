# Scorecard

Updated 2026-12-04 (New York). Every forecast counted here was sealed by its hash before the payout was announced.

**217** forecasts settled · **196** scored · **21** void (the answer was already public when it was made, so it does not count) · **311** still open · 5 duplicates not counted (the same payout forecast twice, or under a fund's old ticker)

## Payout ranges

Each forecast gives an 80% range for a fund's next payout. If the ranges are honest, about 80% of payouts land inside them.

| | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| All time | 185 | 69% | 20% |
| Last 30 days | 185 | 69% | 20% |

| Issuer | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| Roundhill | 51 | 67% | 39% |
| YieldMax | 49 | 73% | 12% |
| GraniteShares | 37 | 84% | 4% |
| REX | 9 | 78% | 14% |
| NEOS | 8 | 38% | 7% |
| Defiance | 7 | 43% | 4% |
| Amplify | 6 | 33% | 30% |
| Kurv | 5 | 60% | 8% |
| Grayscale | 4 | 50% | 104% |
| Global X | 2 | 100% | 8% |
| Westwood | 2 | 50% | 3% |
| First Trust | 1 | 100% | 0% |
| VistaShares | 1 | 0% | 13% |
| Hartford | 1 | 100% | 3% |
| Invesco | 1 | 100% | 7% |
| T. Rowe Price | 1 | 0% | 36% |

| Model | Forecasts | Inside the range | Average error |
| --- | --- | --- | --- |
| range-prov-v1 | 93 | 62% | 28% |
| range-v1 | 32 | 69% | 10% |
| range-v2 | 4 | 100% | 6% |
| range-v3 (current) | 56 | 77% | 12% |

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
| 2026-12-04 | YQQQ | $0.0524–$0.0934 | $0.0434 below |
| 2026-12-04 | YLDW | $0.1736–$0.2248 | $0.169 below |
| 2026-12-04 | WNTR | $0.2292–$0.3668 | $0.3859 above |
| 2026-12-04 | TPRY | $0.1988–$0.2291 | $0.192 below |
| 2026-12-04 | TCAL | $0.2266–$0.2834 | $0.187 below |
| 2026-12-04 | SLJY | $0.3955–$0.5638 | $0.3674 below |
| 2026-12-04 | GDXY | $0.0648–$0.0836 | $0.0598 below |
| 2026-12-04 | ETTY | $0.1724–$0.2805 | $0.1641 below |
| 2026-12-04 | EHY | $0.199–$0.3194 | $0.1867 below |
| 2026-12-04 | DRAY | $0.0818–$0.1226 | $0.0758 below |

## Check it yourself

Each forecast's SHA-256 is in the manifest of the day it was made (`manifests/`), committed here that day, before the payout was announced; its outcome is sealed the same way (`outcomes/`). Full records go to subscribers. To check any forecast, ask for its record, hash it (`shasum -a 256 <id>.json`) and find the hash in that day's manifest. See [README.md](README.md).
