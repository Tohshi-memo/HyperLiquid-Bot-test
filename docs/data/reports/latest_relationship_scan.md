# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T07:37:31.057298+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12774`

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

- `risk_on_high->unknown_24h` score `389.6326` n `54` status `ready` deltaP `0.8681` edge `32.4636` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.6326` n `54` status `ready` deltaP `0.8681` edge `32.4636` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.725` n `74` status `ready` deltaP `0.8681` edge `31.9713` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.4106` n `219` status `ready` deltaP `0.8681` edge `31.6951` maxDD `0.0`
- `risk_on_high->unknown_4h` score `90.4992` n `54` status `ready` deltaP `7.4695` edge `7.4918` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `90.4992` n `54` status `ready` deltaP `7.4695` edge `7.4918` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.1339` n `254` status `ready` deltaP `3.1388` edge `4.5075` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `29.6627` n `83` status `ready` deltaP `-5.0555` edge `2.5332` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0605` n `54` status `ready` deltaP `42.1875` edge `0.0704` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0605` n `54` status `ready` deltaP `42.1875` edge `0.0704` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.8121` n `74` status `ready` deltaP `27.4211` edge `0.0093` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.591` n `74` status `ready` deltaP `25.0891` edge `0.265` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.144` n `54` status `ready` deltaP `18.3209` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.144` n `54` status `ready` deltaP `18.3209` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.9594` n `74` status `ready` deltaP `19.7223` edge `0.0064` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7421` n `74` status `ready` deltaP `15.5941` edge `0.0011` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.4155` n `83` status `ready` deltaP `9.9704` edge `0.0104` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2478` n `83` status `ready` deltaP `8.872` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0177` n `83` status `ready` deltaP `3.9319` edge `0.0703` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0153` n `83` status `ready` deltaP `2.1283` edge `0.0831` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
