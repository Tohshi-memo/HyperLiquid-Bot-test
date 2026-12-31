# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T20:37:52.467341+00:00`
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

- `news_risk_high->unknown_24h` score `409.6065` n `83` status `ready` deltaP `0.5208` edge `34.1304` maxDD `0.0`
- `risk_on_high->unknown_24h` score `408.5037` n `54` status `ready` deltaP `0.5208` edge `34.0385` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `408.5037` n `54` status `ready` deltaP `0.5208` edge `34.0385` maxDD `0.0`
- `market_context_high->unknown_24h` score `275.8545` n `235` status `ready` deltaP `0.5208` edge `22.9844` maxDD `0.0`
- `risk_on_high->unknown_4h` score `166.8262` n `54` status `ready` deltaP `6.4024` edge `13.8595` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `166.8262` n `54` status `ready` deltaP `6.4024` edge `13.8595` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.4442` n `235` status `ready` deltaP `2.1471` edge `8.1233` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.5698` n `83` status `ready` deltaP `-6.5525` edge `4.7021` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `19.8369` n `54` status `ready` deltaP `-5.7939` edge `1.7187` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `19.8369` n `54` status `ready` deltaP `-5.7939` edge `1.7187` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `13.0261` n `235` status `ready` deltaP `2.0863` edge `1.0986` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9499` n `54` status `ready` deltaP `59.8958` edge `0.1098` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9499` n `54` status `ready` deltaP `59.8958` edge `0.1098` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8973` n `83` status `ready` deltaP `37.4205` edge `0.1164` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.4711` n `54` status `ready` deltaP `21.6746` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4711` n `54` status `ready` deltaP `21.6746` edge `0.0142` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `0.9155` n `83` status `ready` deltaP `22.5088` edge `0.1956` maxDD `-3.596`
- `news_risk_high->crypto_alt_4h` score `0.7175` n `83` status `ready` deltaP `15.8224` edge `0.1921` maxDD `-13.0232`
- `news_risk_high->metal_4h` score `0.6991` n `83` status `ready` deltaP `16.4671` edge `-0.0073` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5922` n `83` status `ready` deltaP `13.5632` edge `0.0091` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
