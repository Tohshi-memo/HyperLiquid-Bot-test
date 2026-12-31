# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T22:52:35.950230+00:00`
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

- `news_risk_high->unknown_24h` score `408.8421` n `83` status `ready` deltaP `0.5208` edge `34.0667` maxDD `0.0`
- `risk_on_high->unknown_24h` score `407.7393` n `54` status `ready` deltaP `0.5208` edge `33.9748` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `407.7393` n `54` status `ready` deltaP `0.5208` edge `33.9748` maxDD `0.0`
- `market_context_high->unknown_24h` score `275.0901` n `235` status `ready` deltaP `0.5208` edge `22.9207` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.1938` n `54` status `ready` deltaP `6.4024` edge `14.3068` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.1938` n `54` status `ready` deltaP `6.4024` edge `14.3068` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.8118` n `235` status `ready` deltaP `2.1471` edge `8.5706` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3886` n `83` status `ready` deltaP `-6.5525` edge `5.437` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6557` n `54` status `ready` deltaP `-5.7939` edge `2.4536` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6557` n `54` status `ready` deltaP `-5.7939` edge `2.4536` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8449` n `235` status `ready` deltaP `2.0863` edge `1.8335` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9679` n `54` status `ready` deltaP `59.8958` edge `0.1113` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9679` n `54` status `ready` deltaP `59.8958` edge `0.1113` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6729` n `83` status `ready` deltaP `37.4205` edge `0.0977` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `3.3899` n `83` status `ready` deltaP `3.9928` edge `0.2723` maxDD `-0.6475`
- `risk_on_high->fx_4h` score `1.4967` n `54` status `ready` deltaP `21.9794` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4967` n `54` status `ready` deltaP `21.9794` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.8211` n `83` status `ready` deltaP `22.5088` edge `0.1835` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.8197` n `83` status `ready` deltaP `15.9748` edge `0.1996` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.7977` n `83` status `ready` deltaP `17.5342` edge `-0.0062` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
