# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T23:37:31.575002+00:00`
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

- `market_context_high->unknown_24h` score `911.5086` n `33` status `ready` deltaP `3.4722` edge `75.9359` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.245` n `39` status `ready` deltaP `5.8748` edge `73.8218` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `609.0267` n `39` status `ready` deltaP `-4.2201` edge `50.7901` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.4879` n `38` status `ready` deltaP `-2.2224` edge `19.5216` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.1873` n `38` status `ready` deltaP `5.3183` edge `17.666` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `11.7414` n `39` status `ready` deltaP `8.2873` edge `0.9403` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.7562` n `33` status `ready` deltaP `21.3384` edge `0.8201` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.143` n `33` status `ready` deltaP `18.2134` edge `0.5521` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.4976` n `33` status `ready` deltaP `19.2235` edge `0.2485` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0798` n `33` status `ready` deltaP `23.6585` edge `0.1407` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.8572` n `33` status `ready` deltaP `32.2443` edge `0.1864` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.595` n `33` status `ready` deltaP `28.6932` edge `0.0495` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2505` n `38` status `ready` deltaP `25.4806` edge `0.0407` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.6301` n `39` status `ready` deltaP `24.3189` edge `0.0731` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.16` n `38` status `ready` deltaP `14.2058` edge `0.0244` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0681` n `39` status `ready` deltaP `17.554` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7025` n `38` status `ready` deltaP `9.2667` edge `0.0686` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6709` n `39` status `ready` deltaP `14.7827` edge `-0.0085` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2538` n `39` status `ready` deltaP `7.7823` edge `0.0138` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1518` n `39` status `ready` deltaP `7.0283` edge `-0.0017` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
