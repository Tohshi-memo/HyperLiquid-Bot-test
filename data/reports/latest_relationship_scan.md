# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T23:52:26.743385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12267`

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

- `market_context_high->unknown_24h` score `542.0228` n `171` status `ready` deltaP `0.8651` edge `45.1628` maxDD `0.0`
- `risk_on_high->unknown_24h` score `495.9668` n `51` status `ready` deltaP `0.8651` edge `41.3248` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `495.9668` n `51` status `ready` deltaP `0.8651` edge `41.3248` maxDD `0.0`
- `news_risk_high->unknown_24h` score `495.8888` n `74` status `ready` deltaP `0.8651` edge `41.3183` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.7022` n `233` status `ready` deltaP `5.2423` edge `11.0325` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.2361` n `58` status `ready` deltaP `8.6758` edge `8.1285` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.2361` n `58` status `ready` deltaP `8.6758` edge `8.1285` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9293` n `74` status `ready` deltaP `-5.7533` edge `0.8934` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.369` n `51` status `ready` deltaP `37.4856` edge `0.052` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.369` n `51` status `ready` deltaP `37.4856` edge `0.052` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.2716` n `74` status `ready` deltaP `19.9523` edge `0.2583` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.955` n `74` status `ready` deltaP `17.9707` edge `0.003` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8826` n `74` status `ready` deltaP `22.2669` edge `-0.0338` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6095` n `171` status `ready` deltaP `19.0129` edge `0.0288` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.567` n `74` status `ready` deltaP `10.8108` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4924` n `74` status `ready` deltaP `14.7702` edge `0.0005` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1282` n `74` status `ready` deltaP `6.1701` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0452` n `58` status `ready` deltaP `8.8988` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0452` n `58` status `ready` deltaP `8.8988` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
