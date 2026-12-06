# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T01:07:24.506044+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4227`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_4h` score `989.6663` n `51` status `ready` deltaP `3.6585` edge `82.4478` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.953` n `51` status `ready` deltaP `3.7131` edge `19.0633` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.2437` n `51` status `ready` deltaP `69.7917` edge `5.2217` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9762` n `51` status `ready` deltaP `65.2778` edge `4.4795` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1056` n `51` status `ready` deltaP `38.1944` edge `2.0875` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4529` n `51` status `ready` deltaP `49.7998` edge `1.7644` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1709` n `51` status `ready` deltaP `45.2057` edge `1.354` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0019` n `51` status `ready` deltaP `35.6229` edge `0.4572` maxDD `-1.229`
- `market_context_high->index_24h` score `6.1658` n `51` status `ready` deltaP `40.2778` edge `0.2453` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.1123` n `51` status `ready` deltaP `40.7067` edge `0.6046` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `3.3868` n `37` status `ready` deltaP `39.1192` edge `0.0314` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `3.2961` n `37` status `ready` deltaP `17.9137` edge `0.5432` maxDD `-14.8704`
- `market_context_high->index_4h` score `2.0457` n `51` status `ready` deltaP `20.6779` edge `0.0603` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9465` n `51` status `ready` deltaP `10.5906` edge `0.2993` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4566` n `51` status `ready` deltaP `7.4322` edge `0.2337` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.7069` n `49` status `ready` deltaP `6.709` edge `0.1743` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `0.4289` n `51` status `ready` deltaP `5.4429` edge `0.0757` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3371` n `51` status `ready` deltaP `8.3304` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->crypto_alt_1h` score `0.2506` n `49` status `ready` deltaP `-2.6519` edge `0.1628` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.0832` n `37` status `ready` deltaP `9.7355` edge `0.0089` maxDD `-0.7181`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
