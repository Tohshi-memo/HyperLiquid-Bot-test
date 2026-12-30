# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T07:07:32.540005+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12870`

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

- `risk_on_high->unknown_24h` score `389.4466` n `54` status `ready` deltaP `0.8681` edge `32.4481` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.4466` n `54` status `ready` deltaP `0.8681` edge `32.4481` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.539` n `74` status `ready` deltaP `0.8681` edge `31.9558` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.2246` n `219` status `ready` deltaP `0.8681` edge `31.6796` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.774` n `54` status `ready` deltaP `7.4695` edge `7.2647` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.774` n `54` status `ready` deltaP `7.4695` edge `7.2647` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.4087` n `254` status `ready` deltaP `3.1388` edge `4.2804` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `29.7395` n `83` status `ready` deltaP `-5.0555` edge `2.5396` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0557` n `54` status `ready` deltaP `42.1875` edge `0.07` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0557` n `54` status `ready` deltaP `42.1875` edge `0.07` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.7232` n `74` status `ready` deltaP `27.0739` edge `0.0042` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5902` n `74` status `ready` deltaP `25.0891` edge `0.2649` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1148` n `54` status `ready` deltaP `18.016` edge `0.0089` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1148` n `54` status `ready` deltaP `18.016` edge `0.0089` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.9302` n `74` status `ready` deltaP `19.4174` edge `0.006` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7373` n `74` status `ready` deltaP `15.5941` edge `0.0007` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.3953` n `83` status `ready` deltaP `9.671` edge `0.0098` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2314` n `83` status `ready` deltaP `8.5726` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `-0.032` n `83` status `ready` deltaP `1.9786` edge `0.0827` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `-0.0327` n `83` status `ready` deltaP `3.6325` edge `0.0681` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
