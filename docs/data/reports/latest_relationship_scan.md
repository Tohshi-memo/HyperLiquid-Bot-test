# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T19:07:34.491981+00:00`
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

- `news_risk_high->unknown_24h` score `409.5873` n `83` status `ready` deltaP `0.5208` edge `34.1288` maxDD `0.0`
- `risk_on_high->unknown_24h` score `408.4845` n `54` status `ready` deltaP `0.5208` edge `34.0369` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `408.4845` n `54` status `ready` deltaP `0.5208` edge `34.0369` maxDD `0.0`
- `market_context_high->unknown_24h` score `275.8353` n `235` status `ready` deltaP `0.5208` edge `22.9828` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.4994` n `54` status `ready` deltaP `6.4024` edge `14.1656` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.4994` n `54` status `ready` deltaP `6.4024` edge `14.1656` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.1174` n `235` status `ready` deltaP `2.1471` edge `8.4294` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `56.1829` n `83` status `ready` deltaP `-6.4028` edge `4.7522` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `20.45` n `54` status `ready` deltaP `-5.6442` edge `1.7688` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `20.45` n `54` status `ready` deltaP `-5.6442` edge `1.7688` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `13.6393` n `235` status `ready` deltaP `2.236` edge `1.1487` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9391` n `54` status `ready` deltaP `59.8958` edge `0.1089` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9391` n `54` status `ready` deltaP `59.8958` edge `0.1089` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.0533` n `83` status `ready` deltaP `37.4205` edge `0.1294` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `1.6955` n `83` status `ready` deltaP `3.9928` edge `0.1311` maxDD `-0.6475`
- `risk_on_high->fx_4h` score `1.4699` n `54` status `ready` deltaP `21.6746` edge `0.0141` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4699` n `54` status `ready` deltaP `21.6746` edge `0.0141` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `1.0295` n `83` status `ready` deltaP `22.8561` edge `0.2079` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.625` n `83` status `ready` deltaP `15.7049` edge `-0.0084` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5665` n `83` status `ready` deltaP `13.1141` edge `0.0088` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
