# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T22:37:29.609532+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12477`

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

- `news_risk_high->unknown_24h` score `403.9497` n `83` status `ready` deltaP `0.5208` edge `33.659` maxDD `0.0`
- `risk_on_high->unknown_24h` score `402.8469` n `54` status `ready` deltaP `0.5208` edge `33.5671` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `402.8469` n `54` status `ready` deltaP `0.5208` edge `33.5671` maxDD `0.0`
- `market_context_high->unknown_24h` score `270.1977` n `235` status `ready` deltaP `0.5208` edge `22.513` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.1134` n `54` status `ready` deltaP `6.4024` edge `14.3001` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.1134` n `54` status `ready` deltaP `6.4024` edge `14.3001` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.7314` n `235` status `ready` deltaP `2.1471` edge `8.5639` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.1606` n `83` status `ready` deltaP `-6.5525` edge `5.418` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.4277` n `54` status `ready` deltaP `-5.7939` edge `2.4346` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.4277` n `54` status `ready` deltaP `-5.7939` edge `2.4346` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.6169` n `235` status `ready` deltaP `2.0863` edge `1.8145` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9655` n `54` status `ready` deltaP `59.8958` edge `0.1111` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9655` n `54` status `ready` deltaP `59.8958` edge `0.1111` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6981` n `83` status `ready` deltaP `37.4205` edge `0.0998` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `3.3095` n `83` status `ready` deltaP `3.9928` edge `0.2656` maxDD `-0.6475`
- `risk_on_high->fx_4h` score `1.5089` n `54` status `ready` deltaP `22.1319` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5089` n `54` status `ready` deltaP `22.1319` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.8305` n `83` status `ready` deltaP `22.5088` edge `0.1847` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.8197` n `83` status `ready` deltaP `15.9748` edge `0.1996` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.7843` n `83` status `ready` deltaP `17.3817` edge `-0.0063` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
