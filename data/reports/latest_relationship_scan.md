# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T09:07:53.059003+00:00`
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

- `news_risk_high->unknown_24h` score `405.9514` n `83` status `ready` deltaP `0.8681` edge `33.8235` maxDD `0.0`
- `risk_on_high->unknown_24h` score `405.2278` n `54` status `ready` deltaP `0.8681` edge `33.7632` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `405.2278` n `54` status `ready` deltaP `0.8681` edge `33.7632` maxDD `0.0`
- `market_context_high->unknown_24h` score `328.1962` n `225` status `ready` deltaP `0.8681` edge `27.3439` maxDD `0.0`
- `risk_on_high->unknown_4h` score `149.1358` n `54` status `ready` deltaP `6.4024` edge `12.3853` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `149.1358` n `54` status `ready` deltaP `6.4024` edge `12.3853` maxDD `0.0`
- `market_context_high->unknown_4h` score `79.2858` n `235` status `ready` deltaP `2.1471` edge `6.6101` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `37.7113` n `83` status `ready` deltaP `-6.1034` edge `3.2109` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.6425` n `54` status `ready` deltaP `57.118` edge `0.1027` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6425` n `54` status `ready` deltaP `57.118` edge `0.1027` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.2921` n `83` status `ready` deltaP `40.5455` edge `0.2118` maxDD `-0.2877`
- `risk_on_high->unknown_1h` score `2.0504` n `54` status `ready` deltaP `-5.3448` edge `0.2335` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `2.0504` n `54` status `ready` deltaP `-5.3448` edge `0.2335` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.8056` n `83` status `ready` deltaP `27.3699` edge `0.2773` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.3068` n `54` status `ready` deltaP `19.8453` edge `0.0127` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3068` n `54` status `ready` deltaP `19.8453` edge `0.0127` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9876` n `83` status `ready` deltaP `14.9389` edge `0.2571` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7639` n `83` status `ready` deltaP `16.4671` edge `-0.0019` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6444` n `83` status `ready` deltaP `14.3117` edge `0.0108` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3155` n `83` status `ready` deltaP `10.0696` edge `0.0009` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
