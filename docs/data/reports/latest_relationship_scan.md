# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T12:07:34.273864+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11794`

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

- `news_risk_high->unknown_24h` score `618.1832` n `74` status `ready` deltaP `2.0797` edge `51.5014` maxDD `0.0`
- `market_context_high->unknown_24h` score `570.4724` n `130` status `ready` deltaP `1.3105` edge `47.535` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `132.8925` n `58` status `ready` deltaP `10.0457` edge `11.0074` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `132.8925` n `58` status `ready` deltaP `10.0457` edge `11.0074` maxDD `0.0`
- `market_context_high->unknown_4h` score `58.1204` n `210` status `ready` deltaP `5.76` edge `4.8139` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.984` n `74` status `ready` deltaP `18.1229` edge `0.0044` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7139` n `74` status `ready` deltaP `22.1532` edge `-0.0471` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5048` n `74` status `ready` deltaP `10.0623` edge `0.0008` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4864` n `74` status `ready` deltaP `14.7702` edge `0.0` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1508` n `74` status `ready` deltaP `6.4695` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `-0.1276` n `74` status `ready` deltaP `11.9443` edge `0.1323` maxDD `-3.596`
- `market_context_high->fx_24h` score `-0.173` n `130` status `ready` deltaP `10.7919` edge `0.0184` maxDD `-1.0474`
- `market_context_high->index_1h` score `-0.2072` n `221` status `ready` deltaP `7.0102` edge `0.0` maxDD `-0.8642`
- `risk_on_high->fx_1h` score `-0.2239` n `58` status `ready` deltaP `2.6998` edge `0.0007` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2239` n `58` status `ready` deltaP `2.6998` edge `0.0007` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.346` n `221` status `ready` deltaP `3.0977` edge `-0.0006` maxDD `-0.486`
- `news_risk_high->crypto_alt_1h` score `-0.3536` n `74` status `ready` deltaP `4.2038` edge `0.0252` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
