# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T20:07:44.379148+00:00`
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

- `news_risk_high->unknown_24h` score `409.5573` n `83` status `ready` deltaP `0.5208` edge `34.1263` maxDD `0.0`
- `risk_on_high->unknown_24h` score `408.4545` n `54` status `ready` deltaP `0.5208` edge `34.0344` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `408.4545` n `54` status `ready` deltaP `0.5208` edge `34.0344` maxDD `0.0`
- `market_context_high->unknown_24h` score `275.8053` n `235` status `ready` deltaP `0.5208` edge `22.9803` maxDD `0.0`
- `risk_on_high->unknown_4h` score `167.173` n `54` status `ready` deltaP `6.4024` edge `13.8884` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `167.173` n `54` status `ready` deltaP `6.4024` edge `13.8884` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.791` n `235` status `ready` deltaP `2.1471` edge `8.1522` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.9441` n `83` status `ready` deltaP `-6.4028` edge `4.7323` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `20.2112` n `54` status `ready` deltaP `-5.6442` edge `1.7489` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `20.2112` n `54` status `ready` deltaP `-5.6442` edge `1.7489` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `13.4005` n `235` status `ready` deltaP `2.236` edge `1.1288` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9463` n `54` status `ready` deltaP `59.8958` edge `0.1095` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9463` n `54` status `ready` deltaP `59.8958` edge `0.1095` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9489` n `83` status `ready` deltaP `37.4205` edge `0.1207` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4711` n `54` status `ready` deltaP `21.6746` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4711` n `54` status `ready` deltaP `21.6746` edge `0.0142` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.9444` n `83` status `ready` deltaP `22.5088` edge `0.1993` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.687` n `83` status `ready` deltaP `16.3147` edge `-0.0073` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.6729` n `83` status `ready` deltaP `15.67` edge `0.1894` maxDD `-13.0232`
- `news_risk_high->metal_1h` score `0.6008` n `83` status `ready` deltaP `13.7129` edge `0.0092` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
