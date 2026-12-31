# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T10:22:32.051566+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `415.6426` n `83` status `ready` deltaP `0.8681` edge `34.6311` maxDD `0.0`
- `risk_on_high->unknown_24h` score `414.919` n `54` status `ready` deltaP `0.8681` edge `34.5708` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `414.919` n `54` status `ready` deltaP `0.8681` edge `34.5708` maxDD `0.0`
- `market_context_high->unknown_24h` score `337.8874` n `225` status `ready` deltaP `0.8681` edge `28.1515` maxDD `0.0`
- `risk_on_high->unknown_4h` score `163.0678` n `54` status `ready` deltaP `6.4024` edge `13.5463` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `163.0678` n `54` status `ready` deltaP `6.4024` edge `13.5463` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.2178` n `235` status `ready` deltaP `2.1471` edge `7.7711` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `54.0049` n `83` status `ready` deltaP `-6.1034` edge `4.5687` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.344` n `54` status `ready` deltaP `-5.3448` edge `1.5913` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.344` n `54` status `ready` deltaP `-5.3448` edge `1.5913` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.4168` n `235` status `ready` deltaP `2.5354` edge `0.9615` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.718` n `54` status `ready` deltaP `57.9861` edge `0.1032` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.718` n `54` status `ready` deltaP `57.9861` edge `0.1032` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.111` n `83` status `ready` deltaP `39.6774` edge `0.2025` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6887` n `83` status `ready` deltaP `26.5019` edge `0.2681` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2874` n `54` status `ready` deltaP `19.6928` edge `0.0121` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2874` n `54` status `ready` deltaP `19.6928` edge `0.0121` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.1155` n `83` status `ready` deltaP `15.8069` edge `0.2677` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7567` n `83` status `ready` deltaP `16.4671` edge `-0.0025` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6351` n `83` status `ready` deltaP `14.162` edge `0.0106` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
