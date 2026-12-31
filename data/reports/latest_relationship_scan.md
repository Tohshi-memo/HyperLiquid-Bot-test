# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T04:07:35.703575+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12803`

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

- `risk_on_high->unknown_24h` score `419.9134` n `54` status `ready` deltaP `0.8681` edge `34.987` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `419.9134` n `54` status `ready` deltaP `0.8681` edge `34.987` maxDD `0.0`
- `news_risk_high->unknown_24h` score `377.6962` n `76` status `ready` deltaP `0.8681` edge `31.4689` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.363` n `229` status `ready` deltaP `0.8681` edge `26.6078` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.0994` n `54` status `ready` deltaP `6.4024` edge `10.2156` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.0994` n `54` status `ready` deltaP `6.4024` edge `10.2156` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.3351` n `239` status `ready` deltaP `2.2183` edge `4.5304` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.7905` n `83` status `ready` deltaP `-5.9537` edge `2.9665` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.2891` n `54` status `ready` deltaP `53.6458` edge `0.0964` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.2891` n `54` status `ready` deltaP `53.6458` edge `0.0964` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.6453` n `76` status `ready` deltaP `40.9357` edge `0.1553` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.1678` n `76` status `ready` deltaP `16.6483` edge `0.397` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8289` n `76` status `ready` deltaP `25.9595` edge `0.2897` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2192` n `54` status `ready` deltaP `18.9307` edge `0.0115` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2192` n `54` status `ready` deltaP `18.9307` edge `0.0115` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9535` n `83` status `ready` deltaP `16.4671` edge `0.0139` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.551` n `83` status `ready` deltaP `12.8147` edge `0.0088` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2844` n `83` status `ready` deltaP `9.4708` edge `0.0009` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1912` n `83` status `ready` deltaP `13.152` edge `-0.0002` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0074` n `54` status `ready` deltaP `6.548` edge `0.0028` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
