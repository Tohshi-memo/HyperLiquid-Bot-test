# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T09:22:43.535674+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13110`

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

- `risk_on_high->unknown_24h` score `392.1058` n `54` status `ready` deltaP `0.8681` edge `32.6697` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `392.1058` n `54` status `ready` deltaP `0.8681` edge `32.6697` maxDD `0.0`
- `news_risk_high->unknown_24h` score `386.1982` n `74` status `ready` deltaP `0.8681` edge `32.1774` maxDD `0.0`
- `market_context_high->unknown_24h` score `382.8838` n `219` status `ready` deltaP `0.8681` edge `31.9012` maxDD `0.0`
- `risk_on_high->unknown_4h` score `85.2984` n `54` status `ready` deltaP `7.4695` edge `7.0584` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `85.2984` n `54` status `ready` deltaP `7.4695` edge `7.0584` maxDD `0.0`
- `market_context_high->unknown_4h` score `48.9331` n `254` status `ready` deltaP `3.1388` edge `4.0741` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `28.3163` n `83` status `ready` deltaP `-4.9058` edge `2.42` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1273` n `54` status `ready` deltaP `42.7083` edge `0.0725` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1273` n `54` status `ready` deltaP `42.7083` edge `0.0725` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.1302` n `74` status `ready` deltaP `28.6364` edge `0.0277` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.616` n `74` status `ready` deltaP `25.0891` edge `0.2682` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1768` n `54` status `ready` deltaP `18.6258` edge `0.01` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1768` n `54` status `ready` deltaP `18.6258` edge `0.01` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8166` n `81` status `ready` deltaP `15.4152` edge `0.0085` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.4817` n `83` status `ready` deltaP `11.0183` edge `0.0119` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2742` n `83` status `ready` deltaP `9.3211` edge `0.0006` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.2644` n `81` status `ready` deltaP `14.3048` edge `-0.0002` maxDD `-0.5678`
- `news_risk_high->crypto_major_1h` score `0.0033` n `83` status `ready` deltaP `3.7822` edge `0.0701` maxDD `-5.2699`
- `risk_on_high->fx_1h` score `-0.0175` n `54` status `ready` deltaP `6.3983` edge `0.0025` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
