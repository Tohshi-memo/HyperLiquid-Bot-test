# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T02:37:33.531338+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11547`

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

- `news_risk_high->unknown_24h` score `457.0041` n `83` status `ready` deltaP `0.5208` edge `38.0802` maxDD `0.0`
- `risk_on_high->unknown_24h` score `455.9013` n `54` status `ready` deltaP `0.5208` edge `37.9883` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `455.9013` n `54` status `ready` deltaP `0.5208` edge `37.9883` maxDD `0.0`
- `market_context_high->unknown_24h` score `323.2521` n `235` status `ready` deltaP `0.5208` edge `26.9342` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.3668` n `54` status `ready` deltaP `5.6402` edge `14.3263` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.3668` n `54` status `ready` deltaP `5.6402` edge `14.3263` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.9848` n `235` status `ready` deltaP `1.3849` edge `8.5901` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `64.3587` n `83` status `ready` deltaP `-7.4508` edge `5.4405` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `28.6258` n `54` status `ready` deltaP `-6.6922` edge `2.4571` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6258` n `54` status `ready` deltaP `-6.6922` edge `2.4571` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.815` n `235` status `ready` deltaP `1.188` edge `1.837` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.03` n `54` status `ready` deltaP `60.4166` edge `0.113` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.03` n `54` status `ready` deltaP `60.4166` edge `0.113` maxDD `-0.0622`
- `news_risk_high->unknown_4h` score `3.5629` n `83` status `ready` deltaP `3.2306` edge `0.2918` maxDD `-0.6475`
- `news_risk_high->metal_24h` score `3.3105` n `83` status `ready` deltaP `37.4205` edge `0.0675` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3164` n `54` status `ready` deltaP `19.8453` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3164` n `54` status `ready` deltaP `19.8453` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8743` n `83` status `ready` deltaP `18.2964` edge `-0.0049` maxDD `-0.5375`
- `news_risk_high->crypto_alt_4h` score `0.7325` n `83` status `ready` deltaP `15.3651` edge `0.1964` maxDD `-13.0232`
- `news_risk_high->commodity_24h` score `0.6862` n `83` status `ready` deltaP `22.5088` edge `0.1662` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
