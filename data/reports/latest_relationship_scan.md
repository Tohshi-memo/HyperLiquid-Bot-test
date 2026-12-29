# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T05:37:48.716132+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12594`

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

- `market_context_high->unknown_24h` score `502.5439` n `194` status `ready` deltaP `0.8636` edge `41.8729` maxDD `0.0`
- `news_risk_high->unknown_24h` score `433.8463` n `74` status `ready` deltaP `0.8636` edge `36.1481` maxDD `0.0`
- `risk_on_high->unknown_24h` score `342.8515` n `58` status `ready` deltaP `0.8636` edge `28.5652` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `342.8515` n `58` status `ready` deltaP `0.8636` edge `28.5652` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.0964` n `233` status `ready` deltaP `6.7644` edge `11.0552` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.6302` n `58` status `ready` deltaP `10.1979` edge `8.1512` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.6302` n `58` status `ready` deltaP `10.1979` edge `8.1512` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.7109` n `74` status `ready` deltaP `-5.903` edge `0.8762` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0692` n `58` status `ready` deltaP `34.5631` edge `0.0465` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0692` n `58` status `ready` deltaP `34.5631` edge `0.0465` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7519` n `74` status `ready` deltaP `23.7875` edge `0.2943` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.749` n `74` status `ready` deltaP `17.6622` edge `0.0026` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6712` n `74` status `ready` deltaP `12.0084` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.5494` n `74` status `ready` deltaP `19.6167` edge `-0.0439` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.5479` n `74` status `ready` deltaP `14.6221` edge `-0.0086` maxDD `-0.4576`
- `market_context_high->fx_24h` score `0.5066` n `194` status `ready` deltaP `18.2816` edge `0.0251` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2119` n `58` status `ready` deltaP `11.7908` edge `0.002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2119` n `58` status `ready` deltaP `11.7908` edge `0.002` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0355` n `74` status `ready` deltaP `4.8228` edge `-0.004` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1156` n `58` status `ready` deltaP `4.6459` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
