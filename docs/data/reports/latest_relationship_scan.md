# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T22:22:56.502401+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12507`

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

- `news_risk_high->unknown_24h` score `403.7625` n `83` status `ready` deltaP `0.5208` edge `33.6434` maxDD `0.0`
- `risk_on_high->unknown_24h` score `402.6597` n `54` status `ready` deltaP `0.5208` edge `33.5515` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `402.6597` n `54` status `ready` deltaP `0.5208` edge `33.5515` maxDD `0.0`
- `market_context_high->unknown_24h` score `270.0105` n `235` status `ready` deltaP `0.5208` edge `22.4974` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.1854` n `54` status `ready` deltaP `6.4024` edge `14.3061` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.1854` n `54` status `ready` deltaP `6.4024` edge `14.3061` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.8034` n `235` status `ready` deltaP `2.1471` edge `8.5699` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.1174` n `83` status `ready` deltaP `-6.5525` edge `5.4144` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.3845` n `54` status `ready` deltaP `-5.7939` edge `2.431` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.3845` n `54` status `ready` deltaP `-5.7939` edge `2.431` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.5737` n `235` status `ready` deltaP `2.0863` edge `1.8109` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9631` n `54` status `ready` deltaP `59.8958` edge `0.1109` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9631` n `54` status `ready` deltaP `59.8958` edge `0.1109` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7221` n `83` status `ready` deltaP `37.4205` edge `0.1018` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `3.3815` n `83` status `ready` deltaP `3.9928` edge `0.2716` maxDD `-0.6475`
- `risk_on_high->fx_4h` score `1.5089` n `54` status `ready` deltaP `22.1319` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5089` n `54` status `ready` deltaP `22.1319` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.8406` n `83` status `ready` deltaP `22.5088` edge `0.186` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.8173` n `83` status `ready` deltaP `15.9748` edge `0.1994` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.7709` n `83` status `ready` deltaP `17.2293` edge `-0.0064` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
