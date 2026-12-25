# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T15:07:36.919575+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `11735`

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

- `news_risk_high->unknown_1h` score `28.41` n `38` status `ready` deltaP `-2.34` edge `2.4107` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.523` n `37` status `ready` deltaP `29.017` edge `0.2224` maxDD `-2.1143`
- `news_risk_high->crypto_alt_4h` score `3.1272` n `37` status `ready` deltaP `20.2291` edge `0.1844` maxDD `-2.3598`
- `news_risk_high->commodity_4h` score `1.9105` n `37` status `ready` deltaP `23.0966` edge `0.0415` maxDD `-0.2346`
- `news_risk_high->metal_4h` score `1.7217` n `37` status `ready` deltaP `25.5933` edge `0.0025` maxDD `-0.0384`
- `news_risk_high->metal_1h` score `0.7087` n `38` status `ready` deltaP `12.1967` edge `-0.0009` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.6952` n `38` status `ready` deltaP `11.9603` edge `0.0598` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.5708` n `38` status `ready` deltaP `11.7476` edge `0.0577` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.3509` n `140` status `ready` deltaP `12.0352` edge `0.0568` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.3474` n `37` status `ready` deltaP `15.4747` edge `-0.0007` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.2629` n `38` status `ready` deltaP `8.7929` edge `0.0009` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.4003` n `140` status `ready` deltaP `3.5501` edge `0.0037` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.418` n `140` status `ready` deltaP `2.8443` edge `-0.0002` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5552` n `140` status `ready` deltaP `8.946` edge `0.0001` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.5646` n `140` status `ready` deltaP `0.8982` edge `-0.0019` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.8374` n `140` status `ready` deltaP `3.637` edge `0.0205` maxDD `-1.5022`
- `market_context_high->commodity_1h` score `-0.9994` n `140` status `ready` deltaP `-1.7537` edge `-0.0099` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.0014` n `140` status `ready` deltaP `-3.9722` edge `0.0058` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.1108` n `140` status `ready` deltaP `-1.9164` edge `0.0037` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.5553` n `38` status `ready` deltaP `-10.4003` edge `-0.0061` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
