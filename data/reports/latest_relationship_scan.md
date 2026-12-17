# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T18:52:55.322043+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9041`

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

- `market_context_high->unknown_24h` score `958.7562` n `33` status `ready` deltaP `3.4722` edge `79.8732` maxDD `0.0`
- `news_risk_high->unknown_4h` score `872.9322` n `39` status `ready` deltaP `5.8748` edge `72.7124` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `656.2743` n `39` status `ready` deltaP `-4.2201` edge `54.7274` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `220.1751` n `38` status `ready` deltaP `-2.2224` edge `18.4122` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `184.9605` n `38` status `ready` deltaP `5.468` edge `15.3961` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.2089` n `33` status `ready` deltaP `23.4217` edge `1.0106` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `10.0385` n `33` status `ready` deltaP `21.512` edge `0.7714` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.1001` n `33` status `ready` deltaP `20.2652` edge `0.3751` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.4616` n `33` status `ready` deltaP `35.5429` edge `0.2419` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.326` n `33` status `ready` deltaP `24.0057` edge `0.1589` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7378` n `33` status `ready` deltaP `28.6932` edge `0.0614` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3008` n `38` status `ready` deltaP `25.78` edge `0.0429` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.2346` n `39` status `ready` deltaP `27.6175` edge `0.1286` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.335` n `38` status `ready` deltaP `16.0022` edge `0.027` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1035` n `39` status `ready` deltaP `18.0113` edge `0.0065` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9236` n `39` status `ready` deltaP `16.3071` edge `0.0024` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9161` n `38` status `ready` deltaP `11.8581` edge `0.0787` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4673` n `39` status `ready` deltaP `10.3737` edge `0.0239` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1806` n `39` status `ready` deltaP `7.3277` edge `0.0` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0429` n `38` status `ready` deltaP `6.6752` edge `-0.0031` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
