# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T21:22:37.522187+00:00`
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

- `news_risk_high->unknown_24h` score `397.9125` n `83` status `ready` deltaP `0.5208` edge `33.1559` maxDD `0.0`
- `risk_on_high->unknown_24h` score `396.8097` n `54` status `ready` deltaP `0.5208` edge `33.064` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `396.8097` n `54` status `ready` deltaP `0.5208` edge `33.064` maxDD `0.0`
- `market_context_high->unknown_24h` score `264.1605` n `235` status `ready` deltaP `0.5208` edge `22.0099` maxDD `0.0`
- `risk_on_high->unknown_4h` score `166.6066` n `54` status `ready` deltaP `6.4024` edge `13.8412` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `166.6066` n `54` status `ready` deltaP `6.4024` edge `13.8412` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.2246` n `235` status `ready` deltaP `2.1471` edge `8.105` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.319` n `83` status `ready` deltaP `-6.5525` edge `4.6812` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `19.5861` n `54` status `ready` deltaP `-5.7939` edge `1.6978` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `19.5861` n `54` status `ready` deltaP `-5.7939` edge `1.6978` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `12.7753` n `235` status `ready` deltaP `2.0863` edge `1.0777` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9547` n `54` status `ready` deltaP `59.8958` edge `0.1102` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9547` n `54` status `ready` deltaP `59.8958` edge `0.1102` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8205` n `83` status `ready` deltaP `37.4205` edge `0.11` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4967` n `54` status `ready` deltaP `21.9794` edge `0.0143` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4967` n `54` status `ready` deltaP `21.9794` edge `0.0143` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.8804` n `83` status `ready` deltaP `22.5088` edge `0.1911` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.7873` n `83` status `ready` deltaP `15.9748` edge `0.1969` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.7417` n `83` status `ready` deltaP `16.9244` edge `-0.0068` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5938` n `83` status `ready` deltaP `13.5632` edge `0.0093` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
