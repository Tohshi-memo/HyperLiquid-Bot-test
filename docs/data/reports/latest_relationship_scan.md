# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T00:22:27.322657+00:00`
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

- `market_context_high->unknown_24h` score `901.9746` n `33` status `ready` deltaP `3.4722` edge `75.1414` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.8594` n `39` status `ready` deltaP `5.8748` edge `73.873` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `599.4927` n `39` status `ready` deltaP `-4.2201` edge `49.9956` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `234.1023` n `38` status `ready` deltaP `-2.2224` edge `19.5728` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.8101` n `38` status `ready` deltaP `5.3183` edge `17.7179` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3642` n `39` status `ready` deltaP `8.2873` edge `0.9922` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.5798` n `33` status `ready` deltaP `21.3384` edge `0.8054` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.9635` n `33` status `ready` deltaP `18.0398` edge `0.5383` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.4196` n `33` status `ready` deltaP `19.2235` edge `0.242` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0762` n `33` status `ready` deltaP `23.6585` edge `0.1404` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.7716` n `33` status `ready` deltaP `31.7235` edge `0.1789` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5878` n `33` status `ready` deltaP `28.6932` edge `0.0489` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3308` n `38` status `ready` deltaP `25.78` edge `0.0454` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.5446` n `39` status `ready` deltaP `23.7981` edge `0.0656` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1732` n `38` status `ready` deltaP `14.3555` edge `0.0245` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1071` n `39` status `ready` deltaP `18.0113` edge `0.0068` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.6963` n `38` status `ready` deltaP `9.2667` edge `0.0678` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6685` n `39` status `ready` deltaP `14.7827` edge `-0.0087` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2476` n `39` status `ready` deltaP `7.7823` edge `0.013` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1689` n `39` status `ready` deltaP `7.3277` edge `-0.0015` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
