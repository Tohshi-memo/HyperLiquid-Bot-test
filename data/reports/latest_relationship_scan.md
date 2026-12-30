# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T10:22:37.358258+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13099`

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

- `risk_on_high->unknown_24h` score `394.2262` n `54` status `ready` deltaP `0.8681` edge `32.8464` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `394.2262` n `54` status `ready` deltaP `0.8681` edge `32.8464` maxDD `0.0`
- `news_risk_high->unknown_24h` score `388.3186` n `74` status `ready` deltaP `0.8681` edge `32.3541` maxDD `0.0`
- `market_context_high->unknown_24h` score `385.0042` n `219` status `ready` deltaP `0.8681` edge `32.0779` maxDD `0.0`
- `risk_on_high->unknown_4h` score `84.39` n `54` status `ready` deltaP `7.4695` edge `6.9827` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `84.39` n `54` status `ready` deltaP `7.4695` edge `6.9827` maxDD `0.0`
- `market_context_high->unknown_4h` score `48.0247` n `254` status `ready` deltaP `3.1388` edge `3.9984` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `31.7639` n `83` status `ready` deltaP `-4.9058` edge `2.7073` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.1544` n `54` status `ready` deltaP `42.8819` edge `0.0736` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.1544` n `54` status `ready` deltaP `42.8819` edge `0.0736` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.3177` n `74` status `ready` deltaP `29.3309` edge `0.0387` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6417` n `74` status `ready` deltaP `25.0891` edge `0.2715` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1792` n `54` status `ready` deltaP `18.6258` edge `0.0102` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.6698` n `83` status `ready` deltaP `14.1805` edge `0.0055` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5105` n `83` status `ready` deltaP `11.4674` edge `0.0126` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2665` n `83` status `ready` deltaP `9.1714` edge `0.0006` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1652` n `83` status `ready` deltaP `12.8471` edge `-0.0015` maxDD `-0.7036`
- `news_risk_high->crypto_alt_1h` score `0.0159` n `83` status `ready` deltaP `2.5774` edge `0.0827` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.0105` n `83` status `ready` deltaP `3.7822` edge `0.0707` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
