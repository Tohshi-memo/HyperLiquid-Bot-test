# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T04:07:30.606598+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12723`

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

- `risk_on_high->unknown_24h` score `389.257` n `54` status `ready` deltaP `0.8681` edge `32.4323` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.257` n `54` status `ready` deltaP `0.8681` edge `32.4323` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.3494` n `74` status `ready` deltaP `0.8681` edge `31.94` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.035` n `219` status `ready` deltaP `0.8681` edge `31.6638` maxDD `0.0`
- `risk_on_high->unknown_4h` score `132.3468` n `54` status `ready` deltaP `7.4695` edge `10.9791` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `132.3468` n `54` status `ready` deltaP `7.4695` edge `10.9791` maxDD `0.0`
- `market_context_high->unknown_4h` score `95.9815` n `254` status `ready` deltaP `3.1388` edge `7.9948` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `10.9927` n `74` status `ready` deltaP `-6.9509` edge `0.99` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0166` n `54` status `ready` deltaP `42.0138` edge `0.0679` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0166` n `54` status `ready` deltaP `42.0138` edge `0.0679` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.591` n `74` status `ready` deltaP `25.0891` edge `0.265` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.2673` n `74` status `ready` deltaP `24.9906` edge `-0.0199` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.9639` n `54` status `ready` deltaP `16.3392` edge `0.0075` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9639` n `54` status `ready` deltaP `16.3392` edge `0.0075` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.7793` n `74` status `ready` deltaP `17.7406` edge `0.0046` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7263` n `74` status `ready` deltaP `15.4416` edge `0.0008` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.712` n `74` status `ready` deltaP `12.4575` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0782` n `54` status `ready` deltaP `5.3504` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0782` n `54` status `ready` deltaP `5.3504` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
