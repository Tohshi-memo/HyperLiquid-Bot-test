# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T09:22:34.607821+00:00`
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

- `news_risk_high->unknown_24h` score `409.3918` n `83` status `ready` deltaP `0.8681` edge `34.1102` maxDD `0.0`
- `risk_on_high->unknown_24h` score `408.6682` n `54` status `ready` deltaP `0.8681` edge `34.0499` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `408.6682` n `54` status `ready` deltaP `0.8681` edge `34.0499` maxDD `0.0`
- `market_context_high->unknown_24h` score `331.6366` n `225` status `ready` deltaP `0.8681` edge `27.6306` maxDD `0.0`
- `risk_on_high->unknown_4h` score `153.781` n `54` status `ready` deltaP `6.4024` edge `12.7724` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `153.781` n `54` status `ready` deltaP `6.4024` edge `12.7724` maxDD `0.0`
- `market_context_high->unknown_4h` score `83.931` n `235` status `ready` deltaP `2.1471` edge `6.9972` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `42.2905` n `83` status `ready` deltaP `-6.1034` edge `3.5925` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `6.6296` n `54` status `ready` deltaP `-5.3448` edge `0.6151` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `6.6296` n `54` status `ready` deltaP `-5.3448` edge `0.6151` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.6576` n `54` status `ready` deltaP `57.2916` edge `0.1028` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6576` n `54` status `ready` deltaP `57.2916` edge `0.1028` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.2554` n `83` status `ready` deltaP `40.3719` edge `0.2099` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7833` n `83` status `ready` deltaP `27.1963` edge `0.2756` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2934` n `54` status `ready` deltaP `19.6928` edge `0.0126` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2934` n `54` status `ready` deltaP `19.6928` edge `0.0126` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.0162` n `83` status `ready` deltaP `15.1125` edge `0.2596` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7627` n `83` status `ready` deltaP `16.4671` edge `-0.002` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6444` n `83` status `ready` deltaP `14.3117` edge `0.0108` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3069` n `83` status `ready` deltaP `9.9199` edge `0.0008` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
