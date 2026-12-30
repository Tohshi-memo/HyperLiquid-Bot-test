# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T08:52:36.083114+00:00`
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

- `risk_on_high->unknown_24h` score `390.9418` n `54` status `ready` deltaP `0.8681` edge `32.5727` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `390.9418` n `54` status `ready` deltaP `0.8681` edge `32.5727` maxDD `0.0`
- `news_risk_high->unknown_24h` score `385.0342` n `74` status `ready` deltaP `0.8681` edge `32.0804` maxDD `0.0`
- `market_context_high->unknown_24h` score `381.7198` n `219` status `ready` deltaP `0.8681` edge `31.8042` maxDD `0.0`
- `risk_on_high->unknown_4h` score `89.5392` n `54` status `ready` deltaP `7.4695` edge `7.4118` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `89.5392` n `54` status `ready` deltaP `7.4695` edge `7.4118` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.1739` n `254` status `ready` deltaP `3.1388` edge `4.4275` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `28.2959` n `83` status `ready` deltaP `-5.0555` edge `2.4193` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.105` n `54` status `ready` deltaP `42.5347` edge `0.0718` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.105` n `54` status `ready` deltaP `42.5347` edge `0.0718` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.0376` n `74` status `ready` deltaP `28.2892` edge `0.0223` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6035` n `74` status `ready` deltaP `25.0891` edge `0.2666` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1744` n `54` status `ready` deltaP `18.6258` edge `0.0098` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1744` n `54` status `ready` deltaP `18.6258` edge `0.0098` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9712` n `79` status `ready` deltaP `17.0481` edge `0.0105` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.463` n `83` status `ready` deltaP `10.7189` edge `0.0115` maxDD `-0.221`
- `news_risk_high->fx_4h` score `0.3714` n `79` status `ready` deltaP `15.8363` edge `0.0014` maxDD `-0.4154`
- `news_risk_high->fx_1h` score `0.2571` n `83` status `ready` deltaP `9.0217` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0225` n `83` status `ready` deltaP `3.9319` edge `0.0707` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0249` n `83` status `ready` deltaP `2.1283` edge `0.0823` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
