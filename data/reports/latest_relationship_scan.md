# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T04:07:26.360267+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10830`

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

- `news_risk_high->unknown_4h` score `718.1316` n `39` status `ready` deltaP `-0.2228` edge `59.853` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `620.2264` n `47` status `ready` deltaP `3.125` edge `51.6647` maxDD `0.0`
- `market_context_high->unknown_4h` score `288.0128` n `52` status `ready` deltaP `5.5464` edge `23.9746` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `74.0164` n `52` status `ready` deltaP `2.9825` edge `6.1552` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.5241` n `47` status `ready` deltaP `34.0241` edge `1.0929` maxDD `-0.7506`
- `market_context_high->equity_24h` score `15.4759` n `47` status `ready` deltaP `30.7292` edge `1.0848` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `10.6496` n `47` status `ready` deltaP `20.7373` edge `0.852` maxDD `-6.8892`
- `market_context_high->metal_24h` score `3.4141` n `47` status `ready` deltaP `24.4237` edge `0.1687` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.2269` n `47` status `ready` deltaP `27.7741` edge `0.0979` maxDD `-0.1324`
- `market_context_high->metal_4h` score `2.1862` n `52` status `ready` deltaP `20.3916` edge `0.0685` maxDD `-0.1143`
- `market_context_high->fx_4h` score `2.1605` n `52` status `ready` deltaP `26.8058` edge `0.0227` maxDD `-0.0427`
- `market_context_high->crypto_alt_1h` score `2.0665` n `52` status `ready` deltaP `16.6052` edge `0.1041` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6053` n `39` status `ready` deltaP `21.0327` edge `0.0277` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4728` n `52` status `ready` deltaP `4.8194` edge `0.4222` maxDD `-13.5743`
- `market_context_high->crypto_alt_4h` score `1.3366` n `52` status `ready` deltaP `9.8851` edge `0.1919` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `1.1551` n `39` status `ready` deltaP `18.6054` edge `0.0572` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0337` n `47` status `ready` deltaP `22.0818` edge `0.0225` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.9934` n `52` status `ready` deltaP `7.3699` edge `0.1461` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.8552` n `39` status `ready` deltaP `15.2674` edge `0.0041` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.377` n `52` status `ready` deltaP `10.0645` edge `0.003` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
