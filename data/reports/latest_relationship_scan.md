# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T02:52:34.620413+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12457`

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

- `risk_on_high->unknown_24h` score `419.965` n `54` status `ready` deltaP `0.8681` edge `34.9913` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `419.965` n `54` status `ready` deltaP `0.8681` edge `34.9913` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.0574` n `74` status `ready` deltaP `0.8681` edge `34.499` maxDD `0.0`
- `market_context_high->unknown_24h` score `319.4146` n `229` status `ready` deltaP `0.8681` edge `26.6121` maxDD `0.0`
- `risk_on_high->unknown_4h` score `123.2158` n `54` status `ready` deltaP `6.4024` edge `10.2253` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `123.2158` n `54` status `ready` deltaP `6.4024` edge `10.2253` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.4515` n `239` status `ready` deltaP `2.2183` edge `4.5401` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.8265` n `83` status `ready` deltaP `-6.1034` edge `2.9705` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.1957` n `54` status `ready` deltaP `52.7777` edge `0.0944` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.1957` n `54` status `ready` deltaP `52.7777` edge `0.0944` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.3521` n `74` status `ready` deltaP `40.6156` edge `0.133` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.1982` n `74` status `ready` deltaP `17.3095` edge `0.3965` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.7871` n `74` status `ready` deltaP `24.9155` edge `0.2913` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1742` n `54` status `ready` deltaP `18.4733` edge `0.0108` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1742` n `54` status `ready` deltaP `18.4733` edge `0.0108` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.0447` n `83` status `ready` deltaP `16.4671` edge `0.0215` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.59` n `83` status `ready` deltaP `12.8147` edge `0.0138` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2672` n `83` status `ready` deltaP `9.1714` edge `0.0007` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.162` n `83` status `ready` deltaP `12.6946` edge `-0.0009` maxDD `-0.7036`
- `risk_on_high->fx_1h` score `-0.0245` n `54` status `ready` deltaP `6.2486` edge `0.0026` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
