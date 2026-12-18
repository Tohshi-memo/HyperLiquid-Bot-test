# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T02:22:30.245775+00:00`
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

- `news_risk_high->unknown_4h` score `886.0494` n `39` status `ready` deltaP `5.8748` edge `73.8055` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `875.5422` n `33` status `ready` deltaP `3.4722` edge `72.9387` maxDD `0.0`
- `news_risk_high->unknown_24h` score `573.0603` n `39` status `ready` deltaP `-4.2201` edge `47.7929` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.2923` n `38` status `ready` deltaP `-2.2224` edge `19.5053` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8546` n `38` status `ready` deltaP `4.8692` edge `17.7246` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.4086` n `39` status `ready` deltaP `7.8382` edge `0.9989` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.0146` n `33` status `ready` deltaP `21.3384` edge `0.7583` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.5965` n `33` status `ready` deltaP `17.1717` edge `0.5135` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.284` n `33` status `ready` deltaP `19.2235` edge `0.2307` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0894` n `33` status `ready` deltaP `23.6585` edge `0.1415` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.5746` n `33` status `ready` deltaP `28.6932` edge `0.0478` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.548` n `33` status `ready` deltaP `30.3346` edge `0.1595` maxDD `-2.1381`
- `market_context_high->crypto_alt_1h` score `2.1965` n `38` status `ready` deltaP `25.0315` edge `0.0392` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.321` n `39` status `ready` deltaP `22.4092` edge `0.0462` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.1169` n `39` status `ready` deltaP `18.1637` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1013` n `38` status `ready` deltaP `13.607` edge `0.0235` maxDD `-0.4615`
- `news_risk_high->metal_4h` score `0.6649` n `39` status `ready` deltaP `14.7827` edge `-0.009` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.6429` n `38` status `ready` deltaP `8.8093` edge `0.064` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.1941` n `39` status `ready` deltaP `7.3249` edge `0.0092` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1253` n `39` status `ready` deltaP `6.7289` edge `-0.0031` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
