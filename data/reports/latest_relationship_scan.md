# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T14:23:02.681426+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12510`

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

- `news_risk_high->unknown_24h` score `410.1278` n `83` status `ready` deltaP `0.3472` edge `34.175` maxDD `0.0`
- `risk_on_high->unknown_24h` score `409.4042` n `54` status `ready` deltaP `0.3472` edge `34.1147` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `409.4042` n `54` status `ready` deltaP `0.3472` edge `34.1147` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.3726` n `225` status `ready` deltaP `0.3472` edge `27.6954` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.1566` n `54` status `ready` deltaP `6.4024` edge `14.3037` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.1566` n `54` status `ready` deltaP `6.4024` edge `14.3037` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.3066` n `235` status `ready` deltaP `2.1471` edge `8.5285` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.8586` n `83` status `ready` deltaP `-6.7022` edge `4.5605` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.1977` n `54` status `ready` deltaP `-5.9436` edge `1.5831` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.1977` n `54` status `ready` deltaP `-5.9436` edge `1.5831` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.2705` n `235` status `ready` deltaP `1.9366` edge `0.9533` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9007` n `54` status `ready` deltaP `59.8958` edge `0.1057` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9007` n `54` status `ready` deltaP `59.8958` edge `0.1057` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.6133` n `83` status `ready` deltaP `37.9413` edge `0.1726` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `3.1079` n `83` status `ready` deltaP `3.9928` edge `0.2488` maxDD `-0.6475`
- `news_risk_high->equity_24h` score `1.6268` n `83` status `ready` deltaP `18.4111` edge `0.3159` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.3677` n `54` status `ready` deltaP `20.6075` edge `0.0127` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3677` n `54` status `ready` deltaP `20.6075` edge `0.0127` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `1.3188` n `83` status `ready` deltaP `23.7241` edge `0.2392` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.7591` n `83` status `ready` deltaP `16.4671` edge `-0.0023` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
