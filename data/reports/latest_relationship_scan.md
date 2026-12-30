# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T13:37:33.516565+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `400.597` n `54` status `ready` deltaP `0.8681` edge `33.3773` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `400.597` n `54` status `ready` deltaP `0.8681` edge `33.3773` maxDD `0.0`
- `news_risk_high->unknown_24h` score `394.6894` n `74` status `ready` deltaP `0.8681` edge `32.885` maxDD `0.0`
- `market_context_high->unknown_24h` score `354.0418` n `225` status `ready` deltaP `0.8681` edge `29.4977` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.87` n `54` status `ready` deltaP `7.4695` edge `8.2727` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.87` n `54` status `ready` deltaP `7.4695` edge `8.2727` maxDD `0.0`
- `market_context_high->unknown_4h` score `63.5047` n `254` status `ready` deltaP `3.1388` edge `5.2884` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.3308` n `83` status `ready` deltaP `-5.3549` edge `2.9242` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.2616` n `54` status `ready` deltaP `43.5763` edge `0.0779` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.2616` n `54` status `ready` deltaP `43.5763` edge `0.0779` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.8643` n `74` status `ready` deltaP `31.5878` edge `0.0692` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7213` n `74` status `ready` deltaP `25.0891` edge `0.2817` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1268` n `54` status `ready` deltaP `18.016` edge `0.0099` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1268` n `54` status `ready` deltaP `18.016` edge `0.0099` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7144` n `83` status `ready` deltaP `14.3329` edge `0.0082` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5666` n `83` status `ready` deltaP `12.3656` edge `0.0138` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2182` n `83` status `ready` deltaP `8.2732` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1312` n `83` status `ready` deltaP `12.2373` edge `-0.0018` maxDD `-0.7036`
- `news_risk_high->equity_24h` score `0.1286` n `74` status `ready` deltaP `8.1081` edge `0.1925` maxDD `-8.4057`
- `news_risk_high->crypto_major_1h` score `-0.0159` n `83` status `ready` deltaP `3.6325` edge `0.0695` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
