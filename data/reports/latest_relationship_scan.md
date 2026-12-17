# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T23:22:29.755915+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8981`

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

- `market_context_high->unknown_24h` score `917.4438` n `33` status `ready` deltaP `3.4722` edge `76.4305` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.2702` n `39` status `ready` deltaP `5.8748` edge `73.8239` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `614.9619` n `39` status `ready` deltaP `-4.2201` edge `51.2847` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.5131` n `38` status `ready` deltaP `-2.2224` edge `19.5237` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.0397` n `38` status `ready` deltaP `5.3183` edge `17.6537` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `11.5938` n `39` status `ready` deltaP `8.2873` edge `0.928` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.8174` n `33` status `ready` deltaP `21.3384` edge `0.8252` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.2217` n `33` status `ready` deltaP `18.387` edge `0.5575` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.5252` n `33` status `ready` deltaP `19.2235` edge `0.2508` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0846` n `33` status `ready` deltaP `23.6585` edge `0.1411` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.888` n `33` status `ready` deltaP `32.4179` edge `0.1892` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5986` n `33` status `ready` deltaP `28.6932` edge `0.0498` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2325` n `38` status `ready` deltaP `25.4806` edge `0.0392` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.661` n `39` status `ready` deltaP `24.4925` edge `0.0759` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1624` n `38` status `ready` deltaP `14.2058` edge `0.0246` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0669` n `39` status `ready` deltaP `17.554` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7151` n `38` status `ready` deltaP `9.4191` edge `0.0692` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6733` n `39` status `ready` deltaP `14.7827` edge `-0.0083` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2664` n `39` status `ready` deltaP `7.9347` edge `0.0144` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1541` n `39` status `ready` deltaP `7.0283` edge `-0.0014` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
