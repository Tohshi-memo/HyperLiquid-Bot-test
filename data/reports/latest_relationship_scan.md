# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T02:37:34.836533+00:00`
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

- `news_risk_high->unknown_4h` score `886.0422` n `39` status `ready` deltaP `5.8748` edge `73.8049` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `869.7522` n `33` status `ready` deltaP `3.4722` edge `72.4562` maxDD `0.0`
- `news_risk_high->unknown_24h` score `567.2703` n `39` status `ready` deltaP `-4.2201` edge `47.3104` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.2851` n `38` status `ready` deltaP `-2.2224` edge `19.5047` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8498` n `38` status `ready` deltaP `4.8692` edge `17.7242` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.4038` n `39` status `ready` deltaP `7.8382` edge `0.9985` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.987` n `33` status `ready` deltaP `21.3384` edge `0.756` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.6013` n `33` status `ready` deltaP `17.1717` edge `0.5139` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.2996` n `33` status `ready` deltaP `19.2235` edge `0.232` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1014` n `33` status `ready` deltaP `23.6585` edge `0.1425` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.5758` n `33` status `ready` deltaP `28.6932` edge `0.0479` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5332` n `33` status `ready` deltaP `30.3346` edge `0.1576` maxDD `-2.1381`
- `market_context_high->crypto_alt_1h` score `2.2109` n `38` status `ready` deltaP `25.0315` edge `0.0404` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.3062` n `39` status `ready` deltaP `22.4092` edge `0.0443` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.1157` n `39` status `ready` deltaP `18.1637` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1013` n `38` status `ready` deltaP `13.607` edge `0.0235` maxDD `-0.4615`
- `news_risk_high->metal_4h` score `0.6843` n `39` status `ready` deltaP `14.9351` edge `-0.0084` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.6405` n `38` status `ready` deltaP `8.8093` edge `0.0637` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.1918` n `39` status `ready` deltaP `7.3249` edge `0.0089` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1369` n `39` status `ready` deltaP `6.8786` edge `-0.0026` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
