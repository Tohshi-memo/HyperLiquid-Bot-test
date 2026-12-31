# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T10:07:28.657451+00:00`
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

- `news_risk_high->unknown_24h` score `415.975` n `83` status `ready` deltaP `0.8681` edge `34.6588` maxDD `0.0`
- `risk_on_high->unknown_24h` score `415.2514` n `54` status `ready` deltaP `0.8681` edge `34.5985` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `415.2514` n `54` status `ready` deltaP `0.8681` edge `34.5985` maxDD `0.0`
- `market_context_high->unknown_24h` score `338.2198` n `225` status `ready` deltaP `0.8681` edge `28.1792` maxDD `0.0`
- `risk_on_high->unknown_4h` score `163.0774` n `54` status `ready` deltaP `6.4024` edge `13.5471` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `163.0774` n `54` status `ready` deltaP `6.4024` edge `13.5471` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.2274` n `235` status `ready` deltaP `2.1471` edge `7.7719` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `51.4261` n `83` status `ready` deltaP `-6.1034` edge `4.3538` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `15.7652` n `54` status `ready` deltaP `-5.3448` edge `1.3764` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `15.7652` n `54` status `ready` deltaP `-5.3448` edge `1.3764` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `8.838` n `235` status `ready` deltaP `2.5354` edge `0.7466` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.7029` n `54` status `ready` deltaP `57.8125` edge `0.1031` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.7029` n `54` status `ready` deltaP `57.8125` edge `0.1031` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.1453` n `83` status `ready` deltaP `39.851` edge `0.2042` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7133` n `83` status `ready` deltaP `26.6755` edge `0.2701` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2886` n `54` status `ready` deltaP `19.6928` edge `0.0122` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2886` n `54` status `ready` deltaP `19.6928` edge `0.0122` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.0916` n `83` status `ready` deltaP `15.6333` edge `0.2658` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7567` n `83` status `ready` deltaP `16.4671` edge `-0.0025` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6343` n `83` status `ready` deltaP `14.162` edge `0.0105` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
