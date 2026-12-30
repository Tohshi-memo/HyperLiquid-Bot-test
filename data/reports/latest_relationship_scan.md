# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T06:52:32.639522+00:00`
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

- `risk_on_high->unknown_24h` score `389.3626` n `54` status `ready` deltaP `0.8681` edge `32.4411` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.3626` n `54` status `ready` deltaP `0.8681` edge `32.4411` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.455` n `74` status `ready` deltaP `0.8681` edge `31.9488` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.1406` n `219` status `ready` deltaP `0.8681` edge `31.6726` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.7368` n `54` status `ready` deltaP `7.4695` edge `7.2616` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.7368` n `54` status `ready` deltaP `7.4695` edge `7.2616` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.3715` n `254` status `ready` deltaP `3.1388` edge `4.2773` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `31.7339` n `83` status `ready` deltaP `-4.9058` edge `2.7048` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0533` n `54` status `ready` deltaP `42.1875` edge `0.0698` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0533` n `54` status `ready` deltaP `42.1875` edge `0.0698` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.6817` n `74` status `ready` deltaP `26.9003` edge `0.0019` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5879` n `74` status `ready` deltaP `25.0891` edge `0.2646` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1002` n `54` status `ready` deltaP `17.8636` edge `0.0087` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1002` n `54` status `ready` deltaP `17.8636` edge `0.0087` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.9156` n `74` status `ready` deltaP `19.265` edge `0.0058` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7349` n `74` status `ready` deltaP `15.5941` edge `0.0005` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.3867` n `83` status `ready` deltaP `9.5213` edge `0.0097` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2306` n `83` status `ready` deltaP `8.5726` edge `0.0` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `-0.0512` n `83` status `ready` deltaP `1.8289` edge `0.0821` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `-0.0555` n `83` status `ready` deltaP `3.4828` edge `0.0672` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
