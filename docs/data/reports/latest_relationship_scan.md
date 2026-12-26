# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T17:37:29.337413+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12633`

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

- `news_risk_high->unknown_24h` score `1057.3163` n `32` status `ready` deltaP `9.3588` edge `88.0473` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8693` n `74` status `ready` deltaP `-3.3581` edge `1.7891` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.6653` n `32` status `ready` deltaP `43.49` edge `0.1111` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2566` n `32` status `ready` deltaP `42.8076` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5979` n `32` status `ready` deltaP `32.8964` edge `0.0225` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `1.1521` n `74` status `ready` deltaP `20.9294` edge `-0.0003` maxDD `-0.4576`
- `market_context_high->equity_24h` score `0.955` n `122` status `ready` deltaP `11.089` edge `0.3891` maxDD `-17.009`
- `market_context_high->index_24h` score `0.7701` n `122` status `ready` deltaP `15.9886` edge `0.0356` maxDD `-1.2412`
- `news_risk_high->fx_4h` score `0.6745` n `74` status `ready` deltaP `16.5211` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5766` n `74` status `ready` deltaP `10.8108` edge `0.0018` maxDD `-0.0655`
- `market_context_high->metal_24h` score `0.4566` n `122` status `ready` deltaP `10.0207` edge `0.0707` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1741` n `74` status `ready` deltaP `7.218` edge `-0.0022` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2438` n `74` status `ready` deltaP `5.5511` edge `0.0303` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3269` n `131` status `ready` deltaP `4.3185` edge `0.001` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.3339` n `131` status `ready` deltaP `4.4225` edge `0.0064` maxDD `-0.9622`
- `market_context_high->index_4h` score `-0.5801` n `122` status `ready` deltaP `2.9738` edge `0.0115` maxDD `-0.7887`
- `market_context_high->commodity_4h` score `-0.6052` n `122` status `ready` deltaP `8.4791` edge `-0.0032` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.666` n `74` status `ready` deltaP `1.9583` edge `-0.0034` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7365` n `131` status `ready` deltaP `-1.145` edge `-0.0026` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
