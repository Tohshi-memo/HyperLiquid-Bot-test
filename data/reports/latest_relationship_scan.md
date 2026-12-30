# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T08:22:34.487584+00:00`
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

- `risk_on_high->unknown_24h` score `389.8798` n `54` status `ready` deltaP `0.8681` edge `32.4842` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.8798` n `54` status `ready` deltaP `0.8681` edge `32.4842` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.9722` n `74` status `ready` deltaP `0.8681` edge `31.9919` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.6578` n `219` status `ready` deltaP `0.8681` edge `31.7157` maxDD `0.0`
- `risk_on_high->unknown_4h` score `93.7812` n `54` status `ready` deltaP `7.4695` edge `7.7653` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `93.7812` n `54` status `ready` deltaP `7.4695` edge `7.7653` maxDD `0.0`
- `market_context_high->unknown_4h` score `57.4159` n `254` status `ready` deltaP `3.1388` edge `4.781` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `28.3103` n `83` status `ready` deltaP `-5.0555` edge `2.4205` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0966` n `54` status `ready` deltaP `42.5347` edge `0.0711` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0966` n `54` status `ready` deltaP `42.5347` edge `0.0711` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.945` n `74` status `ready` deltaP `27.942` edge `0.0169` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5957` n `74` status `ready` deltaP `25.0891` edge `0.2656` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.172` n `54` status `ready` deltaP `18.6258` edge `0.0096` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.172` n `54` status `ready` deltaP `18.6258` edge `0.0096` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8953` n `77` status `ready` deltaP `16.4892` edge `0.0079` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7462` n `77` status `ready` deltaP `17.4474` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.4459` n `83` status `ready` deltaP `10.4195` edge `0.0113` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2563` n `83` status `ready` deltaP `9.0217` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0452` n `83` status `ready` deltaP `4.0816` edge `0.0716` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0213` n `83` status `ready` deltaP `2.1283` edge `0.0826` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
