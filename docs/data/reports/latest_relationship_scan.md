# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T15:52:31.448469+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8880`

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

- `market_context_high->unknown_24h` score `961.827` n `33` status `ready` deltaP `3.4722` edge `80.1291` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.3548` n `39` status `ready` deltaP `4.5028` edge `72.8401` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3451` n `39` status `ready` deltaP `-4.2201` edge `54.9833` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.574` n `33` status `ready` deltaP `9.1648` edge `26.743` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8462` n `38` status `ready` deltaP `4.8692` edge `15.4739` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.2656` n `33` status `ready` deltaP `25.5051` edge `1.1681` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.6412` n `33` status `ready` deltaP `23.5954` edge `0.9744` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.0503` n `33` status `ready` deltaP `21.8277` edge `0.5272` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.8336` n `33` status `ready` deltaP `37.6263` edge `0.2757` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.8154` n `33` status `ready` deltaP `26.089` edge `0.1858` maxDD `-1.6753`
- `market_context_high->index_24h` score `3.0169` n `33` status `ready` deltaP `30.0821` edge `0.0754` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.6065` n `39` status `ready` deltaP `29.7009` edge `0.1624` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.4831` n `38` status `ready` deltaP `26.5285` edge `0.0531` maxDD `-0.8425`
- `market_context_high->commodity_4h` score `1.3197` n `33` status `ready` deltaP `17.2949` edge `0.0942` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.3194` n `38` status `ready` deltaP `15.8525` edge `0.0267` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.208` n `39` status `ready` deltaP `19.0784` edge `0.0081` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.1124` n `39` status `ready` deltaP `17.5266` edge `0.01` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4491` n `39` status `ready` deltaP `10.0688` edge `0.0236` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.3859` n `33` status `ready` deltaP `9.3681` edge `0.0164` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2826` n `39` status `ready` deltaP `8.8247` edge `0.0031` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
