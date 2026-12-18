# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T02:11:55.933266+00:00`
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

- `news_risk_high->unknown_4h` score `886.0386` n `39` status `ready` deltaP `5.8748` edge `73.8046` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `881.3418` n `33` status `ready` deltaP `3.4722` edge `73.422` maxDD `0.0`
- `news_risk_high->unknown_24h` score `578.8599` n `39` status `ready` deltaP `-4.2201` edge `48.2762` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.2815` n `38` status `ready` deltaP `-2.2224` edge `19.5044` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8378` n `38` status `ready` deltaP `4.8692` edge `17.7232` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3918` n `39` status `ready` deltaP `7.8382` edge `0.9975` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.0614` n `33` status `ready` deltaP `21.3384` edge `0.7622` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.6164` n `33` status `ready` deltaP `17.3454` edge `0.514` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.2744` n `33` status `ready` deltaP `19.2235` edge `0.2299` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0822` n `33` status `ready` deltaP `23.6585` edge `0.1409` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.5742` n `33` status `ready` deltaP `30.5082` edge `0.1617` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5734` n `33` status `ready` deltaP `28.6932` edge `0.0477` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.1905` n `38` status `ready` deltaP `25.0315` edge `0.0387` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.3472` n `39` status `ready` deltaP `22.5828` edge `0.0484` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.1181` n `39` status `ready` deltaP `18.1637` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1157` n `38` status `ready` deltaP `13.7567` edge `0.0237` maxDD `-0.4615`
- `news_risk_high->metal_4h` score `0.6515` n `39` status `ready` deltaP `14.6303` edge `-0.0091` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.6468` n `38` status `ready` deltaP `8.8093` edge `0.0645` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.198` n `39` status `ready` deltaP `7.3249` edge `0.0097` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1253` n `39` status `ready` deltaP `6.7289` edge `-0.0031` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
