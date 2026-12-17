# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T18:37:29.549722+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9041`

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

- `market_context_high->unknown_24h` score `960.2154` n `33` status `ready` deltaP `3.4722` edge `79.9948` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.0194` n `39` status `ready` deltaP `5.8748` edge `72.803` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `657.7335` n `39` status `ready` deltaP `-4.2201` edge `54.849` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `221.2623` n `38` status `ready` deltaP `-2.2224` edge `18.5028` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `184.8849` n `38` status `ready` deltaP `5.3183` edge `15.3908` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.3644` n `33` status `ready` deltaP `23.5954` edge `1.0224` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `10.224` n `33` status `ready` deltaP `21.6856` edge `0.7857` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.2093` n `33` status `ready` deltaP `20.2652` edge `0.3842` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.4925` n `33` status `ready` deltaP `35.7166` edge `0.2447` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.3602` n `33` status `ready` deltaP `24.1793` edge `0.1606` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7474` n `33` status `ready` deltaP `28.6932` edge `0.0622` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2864` n `38` status `ready` deltaP `25.6303` edge `0.0427` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.2654` n `39` status `ready` deltaP `27.7912` edge `0.1314` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.335` n `38` status `ready` deltaP `16.0022` edge `0.027` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1169` n `39` status `ready` deltaP `18.1637` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9442` n `39` status `ready` deltaP `16.4595` edge `0.0031` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9184` n `38` status `ready` deltaP `11.8581` edge `0.079` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4697` n `39` status `ready` deltaP `10.3737` edge `0.0242` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1821` n `39` status `ready` deltaP `7.3277` edge `0.0002` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0341` n `38` status `ready` deltaP `6.8276` edge `-0.003` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
