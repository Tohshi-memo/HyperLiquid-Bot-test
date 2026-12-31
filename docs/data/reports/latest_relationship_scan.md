# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T11:07:31.663425+00:00`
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

- `news_risk_high->unknown_24h` score `414.5786` n `83` status `ready` deltaP `0.3472` edge `34.5459` maxDD `0.0`
- `risk_on_high->unknown_24h` score `413.855` n `54` status `ready` deltaP `0.3472` edge `34.4856` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `413.855` n `54` status `ready` deltaP `0.3472` edge `34.4856` maxDD `0.0`
- `market_context_high->unknown_24h` score `336.8234` n `225` status `ready` deltaP `0.3472` edge `28.0663` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.7954` n `54` status `ready` deltaP `6.4024` edge `14.0236` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.7954` n `54` status `ready` deltaP `6.4024` edge `14.0236` maxDD `0.0`
- `market_context_high->unknown_4h` score `98.9454` n `235` status `ready` deltaP `2.1471` edge `8.2484` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.8478` n `83` status `ready` deltaP `-6.5525` edge `4.5586` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.1869` n `54` status `ready` deltaP `-5.7939` edge `1.5812` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.1869` n `54` status `ready` deltaP `-5.7939` edge `1.5812` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.2597` n `235` status `ready` deltaP `2.0863` edge `0.9514` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.7668` n `54` status `ready` deltaP `58.5069` edge `0.1038` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.7668` n `54` status `ready` deltaP `58.5069` edge `0.1038` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.0082` n `83` status `ready` deltaP `39.1566` edge `0.1974` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6124` n `83` status `ready` deltaP `25.9811` edge `0.2618` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.285` n `54` status `ready` deltaP `19.6928` edge `0.0119` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.285` n `54` status `ready` deltaP `19.6928` edge `0.0119` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.1948` n `83` status `ready` deltaP `16.3278` edge `0.2744` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7639` n `83` status `ready` deltaP `16.4671` edge `-0.0019` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6475` n `83` status `ready` deltaP `14.3117` edge `0.0112` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
