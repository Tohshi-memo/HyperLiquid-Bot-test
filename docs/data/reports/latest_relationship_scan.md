# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T06:22:32.736803+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12894`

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

- `risk_on_high->unknown_24h` score `389.2198` n `54` status `ready` deltaP `0.8681` edge `32.4292` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.2198` n `54` status `ready` deltaP `0.8681` edge `32.4292` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.3122` n `74` status `ready` deltaP `0.8681` edge `31.9369` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.9978` n `219` status `ready` deltaP `0.8681` edge `31.6607` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.7332` n `54` status `ready` deltaP `7.4695` edge `7.2613` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.7332` n `54` status `ready` deltaP `7.4695` edge `7.2613` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.3679` n `254` status `ready` deltaP `3.1388` edge `4.277` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `7.0106` n `81` status `ready` deltaP `-5.0824` edge `0.6457` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0485` n `54` status `ready` deltaP `42.1875` edge `0.0694` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0485` n `54` status `ready` deltaP `42.1875` edge `0.0694` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.6023` n `74` status `ready` deltaP `26.5531` edge `-0.0024` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5848` n `74` status `ready` deltaP `25.0891` edge `0.2642` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.071` n `54` status `ready` deltaP `17.5587` edge `0.0083` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.071` n `54` status `ready` deltaP `17.5587` edge `0.0083` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8864` n `74` status `ready` deltaP `18.9601` edge `0.0054` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7325` n `74` status `ready` deltaP `15.5941` edge `0.0003` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.3543` n `81` status `ready` deltaP `8.958` edge `0.0093` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3046` n `81` status `ready` deltaP `9.8211` edge `0.0006` maxDD `-0.1614`
- `risk_on_high->unknown_1h` score `0.2058` n `54` status `ready` deltaP `-3.8478` edge `0.0698` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.2058` n `54` status `ready` deltaP `-3.8478` edge `0.0698` maxDD `-1.1601`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
