# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T01:52:31.973081+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12361`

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

- `risk_on_high->unknown_24h` score `420.0622` n `54` status `ready` deltaP `0.8681` edge `34.9994` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.0622` n `54` status `ready` deltaP `0.8681` edge `34.9994` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.1546` n `74` status `ready` deltaP `0.8681` edge `34.5071` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.5118` n `229` status `ready` deltaP `0.8681` edge `26.6202` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.4838` n `54` status `ready` deltaP `6.7073` edge `10.2456` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.4838` n `54` status `ready` deltaP `6.7073` edge `10.2456` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.7195` n `239` status `ready` deltaP `2.5232` edge `4.5604` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8828` n `83` status `ready` deltaP `-5.804` edge `2.9732` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.1173` n `54` status `ready` deltaP `52.0833` edge `0.0925` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.1173` n `54` status `ready` deltaP `52.0833` edge `0.0925` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.29` n `74` status `ready` deltaP `40.0947` edge `0.1313` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0857` n `74` status `ready` deltaP `16.615` edge `0.3867` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8227` n `74` status `ready` deltaP `25.0891` edge `0.2947` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1182` n `54` status `ready` deltaP `17.8636` edge `0.0102` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1182` n `54` status `ready` deltaP `17.8636` edge `0.0102` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0435` n `83` status `ready` deltaP `16.4671` edge `0.0214` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5993` n `83` status `ready` deltaP `12.8147` edge `0.015` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2338` n `83` status `ready` deltaP `8.5726` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1256` n `83` status `ready` deltaP `12.0849` edge `-0.0015` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.058` n `54` status `ready` deltaP `5.6498` edge `0.0023` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
