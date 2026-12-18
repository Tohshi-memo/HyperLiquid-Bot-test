# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T00:07:29.196858+00:00`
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

- `market_context_high->unknown_24h` score `904.0098` n `33` status `ready` deltaP `3.4722` edge `75.311` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.9182` n `39` status `ready` deltaP `5.8748` edge `73.8779` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `601.5279` n `39` status `ready` deltaP `-4.2201` edge `50.1652` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `234.1611` n `38` status `ready` deltaP `-2.2224` edge `19.5777` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8017` n `38` status `ready` deltaP `5.3183` edge `17.7172` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3558` n `39` status `ready` deltaP `8.2873` edge `0.9915` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.653` n `33` status `ready` deltaP `21.3384` edge `0.8115` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.0247` n `33` status `ready` deltaP `18.0398` edge `0.5434` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.4484` n `33` status `ready` deltaP `19.2235` edge `0.2444` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0762` n `33` status `ready` deltaP `23.6585` edge `0.1404` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.7993` n `33` status `ready` deltaP `31.8971` edge `0.1813` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5902` n `33` status `ready` deltaP `28.6932` edge `0.0491` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3224` n `38` status `ready` deltaP `25.78` edge `0.0447` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.5723` n `39` status `ready` deltaP `23.9717` edge `0.068` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.16` n `38` status `ready` deltaP `14.2058` edge `0.0244` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0937` n `39` status `ready` deltaP `17.8588` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.6971` n `38` status `ready` deltaP `9.2667` edge `0.0679` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6673` n `39` status `ready` deltaP `14.7827` edge `-0.0088` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2483` n `39` status `ready` deltaP `7.7823` edge `0.0131` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1689` n `39` status `ready` deltaP `7.3277` edge `-0.0015` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
