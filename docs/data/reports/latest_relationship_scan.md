# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T21:07:36.842891+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9065`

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

- `market_context_high->unknown_24h` score `949.8114` n `33` status `ready` deltaP `3.4722` edge `79.1278` maxDD `0.0`
- `news_risk_high->unknown_4h` score `876.2814` n `39` status `ready` deltaP `5.8748` edge `72.9915` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `647.3295` n `39` status `ready` deltaP `-4.2201` edge `53.982` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `223.5243` n `38` status `ready` deltaP `-2.2224` edge `18.6913` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `193.1901` n `38` status `ready` deltaP `5.468` edge `16.0819` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.8131` n `33` status `ready` deltaP `21.8592` edge `0.9047` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `8.4039` n `33` status `ready` deltaP `19.9495` edge `0.6456` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.0196` n `33` status `ready` deltaP `19.2235` edge `0.292` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.1713` n `33` status `ready` deltaP `33.9804` edge `0.2151` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.1458` n `33` status `ready` deltaP `23.6585` edge `0.1462` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6502` n `33` status `ready` deltaP `28.6932` edge `0.0541` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2001` n `38` status `ready` deltaP `25.1812` edge `0.0385` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.9443` n `39` status `ready` deltaP `26.055` edge `0.1018` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2343` n `38` status `ready` deltaP `14.9543` edge `0.0256` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8152` n `38` status `ready` deltaP `10.6386` edge `0.0739` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.7287` n `39` status `ready` deltaP `14.9351` edge `-0.0047` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3665` n `39` status `ready` deltaP `9.1542` edge `0.0191` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1401` n `39` status `ready` deltaP `6.7289` edge `-0.0012` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0705` n `38` status `ready` deltaP `6.2179` edge `-0.0036` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
