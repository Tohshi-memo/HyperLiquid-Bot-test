# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T00:22:37.147759+00:00`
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

- `market_context_high->unknown_24h` score `542.3348` n `173` status `ready` deltaP `0.8651` edge `45.1888` maxDD `0.0`
- `risk_on_high->unknown_24h` score `514.514` n `53` status `ready` deltaP `0.8651` edge `42.8704` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `514.514` n `53` status `ready` deltaP `0.8651` edge `42.8704` maxDD `0.0`
- `news_risk_high->unknown_24h` score `488.9156` n `74` status `ready` deltaP `0.8651` edge `40.7372` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.7994` n `233` status `ready` deltaP `5.2423` edge `11.0406` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.3333` n `58` status `ready` deltaP `8.6758` edge `8.1366` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.3333` n `58` status `ready` deltaP `8.6758` edge `8.1366` maxDD `0.0`
- `news_risk_high->unknown_1h` score `10.0205` n `74` status `ready` deltaP `-5.7533` edge `0.901` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.3747` n `53` status `ready` deltaP `37.7815` edge `0.0505` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.3747` n `53` status `ready` deltaP `37.7815` edge `0.0505` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.3201` n `74` status `ready` deltaP `20.2983` edge `0.2622` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9259` n `74` status `ready` deltaP `17.6663` edge `0.0026` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8802` n `74` status `ready` deltaP `22.2669` edge `-0.034` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6315` n `173` status `ready` deltaP `19.3171` edge `0.0286` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.5922` n `74` status `ready` deltaP `11.1102` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.518` n `74` status `ready` deltaP `15.0746` edge `0.0006` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1189` n `74` status `ready` deltaP `6.0204` edge `-0.0013` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0618` n `58` status `ready` deltaP `9.2032` edge `0.0` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0618` n `58` status `ready` deltaP `9.2032` edge `0.0` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.167` n `58` status `ready` deltaP `3.7477` edge `0.001` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
