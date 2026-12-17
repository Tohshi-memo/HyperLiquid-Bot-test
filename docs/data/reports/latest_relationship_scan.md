# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T21:22:36.425266+00:00`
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

- `market_context_high->unknown_24h` score `948.3318` n `33` status `ready` deltaP `3.4722` edge `79.0045` maxDD `0.0`
- `news_risk_high->unknown_4h` score `875.8626` n `39` status `ready` deltaP `5.8748` edge `72.9566` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `645.8499` n `39` status `ready` deltaP `-4.2201` edge `53.8587` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `223.1055` n `38` status `ready` deltaP `-2.2224` edge `18.6564` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `197.2581` n `38` status `ready` deltaP `5.468` edge `16.4209` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.6883` n `33` status `ready` deltaP `21.8592` edge `0.8943` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `8.246` n `33` status `ready` deltaP `19.7759` edge `0.6336` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.9488` n `33` status `ready` deltaP `19.2235` edge `0.2861` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.1389` n `33` status `ready` deltaP `33.8068` edge `0.2121` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.135` n `33` status `ready` deltaP `23.6585` edge `0.1453` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6442` n `33` status `ready` deltaP `28.6932` edge `0.0536` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2145` n `38` status `ready` deltaP `25.3309` edge `0.0387` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.9118` n `39` status `ready` deltaP `25.8814` edge `0.0988` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2199` n `38` status `ready` deltaP `14.8046` edge `0.0254` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0621` n `39` status `ready` deltaP `17.554` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8113` n `38` status `ready` deltaP `10.6386` edge `0.0734` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.7105` n `39` status `ready` deltaP `14.7827` edge `-0.0052` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3626` n `39` status `ready` deltaP `9.1542` edge `0.0186` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1401` n `39` status `ready` deltaP `6.7289` edge `-0.0012` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0698` n `38` status `ready` deltaP `6.2179` edge `-0.0035` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
