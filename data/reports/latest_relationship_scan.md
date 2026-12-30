# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T13:52:38.175105+00:00`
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

- `risk_on_high->unknown_24h` score `401.1094` n `54` status `ready` deltaP `0.8681` edge `33.42` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `401.1094` n `54` status `ready` deltaP `0.8681` edge `33.42` maxDD `0.0`
- `news_risk_high->unknown_24h` score `395.2018` n `74` status `ready` deltaP `0.8681` edge `32.9277` maxDD `0.0`
- `market_context_high->unknown_24h` score `348.5086` n `226` status `ready` deltaP `0.8681` edge `29.0366` maxDD `0.0`
- `risk_on_high->unknown_4h` score `101.604` n `54` status `ready` deltaP `7.4695` edge `8.4172` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `101.604` n `54` status `ready` deltaP `7.4695` edge `8.4172` maxDD `0.0`
- `market_context_high->unknown_4h` score `65.2387` n `254` status `ready` deltaP `3.1388` edge `5.4329` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `36.0` n `83` status `ready` deltaP `-5.3549` edge `3.0633` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.2791` n `54` status `ready` deltaP `43.75` edge `0.0782` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.2791` n `54` status `ready` deltaP `43.75` edge `0.0782` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.9022` n `74` status `ready` deltaP `31.7614` edge `0.0712` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.726` n `74` status `ready` deltaP `25.0891` edge `0.2823` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1268` n `54` status `ready` deltaP `18.016` edge `0.0099` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1268` n `54` status `ready` deltaP `18.016` edge `0.0099` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7278` n `83` status `ready` deltaP `14.4854` edge `0.0083` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5557` n `83` status `ready` deltaP `12.2159` edge `0.0134` maxDD `-0.221`
- `risk_on_high->unknown_1h` score `0.4123` n `54` status `ready` deltaP `-4.5963` edge `0.092` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.4123` n `54` status `ready` deltaP `-4.5963` edge `0.092` maxDD `-1.1601`
- `news_risk_high->fx_1h` score `0.2174` n `83` status `ready` deltaP `8.2732` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->equity_24h` score `0.1727` n `74` status `ready` deltaP `8.2817` edge `0.197` maxDD `-8.4057`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
