# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T17:52:27.776586+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->equity_24h` score `4.5926` n `80` status `ready` deltaP `16.0764` edge `0.2952` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3602` n `80` status `ready` deltaP `27.7778` edge `0.0115` maxDD `0.0`
- `market_context_high->index_24h` score `1.0262` n `80` status `ready` deltaP `13.4722` edge `0.0484` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2402` n `92` status `ready` deltaP `8.3181` edge `-0.0006` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.3298` n `80` status `ready` deltaP `7.1875` edge `-0.0016` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4283` n `92` status `ready` deltaP `-2.0958` edge `0.0053` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5605` n `92` status `ready` deltaP `-1.4254` edge `-0.0041` maxDD `-0.6603`
- `market_context_high->metal_4h` score `-0.6432` n `92` status `ready` deltaP `-2.0612` edge `0.0049` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6448` n `92` status `ready` deltaP `-4.2697` edge `-0.003` maxDD `-0.4295`
- `market_context_high->fx_4h` score `-1.0158` n `92` status `ready` deltaP `-1.299` edge `-0.0092` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.2857` n `80` status `ready` deltaP `1.6667` edge `-0.0712` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3036` n `92` status `ready` deltaP `-4.328` edge `0.0654` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6232` n `92` status `ready` deltaP `-15.5223` edge `0.0299` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8382` n `92` status `ready` deltaP `-10.1802` edge `0.007` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8696` n `92` status `ready` deltaP `-4.491` edge `-0.0328` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2572` n `92` status `ready` deltaP `-9.4442` edge `-0.0276` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5015` n `92` status `ready` deltaP `4.3213` edge `0.1276` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5074` n `92` status `ready` deltaP `-14.0979` edge `-0.1086` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-8.5529` n `92` status `ready` deltaP `1.7895` edge `-0.718` maxDD `-0.2001`
- `market_context_high->crypto_alt_4h` score `-8.8763` n `92` status `ready` deltaP `-12.5332` edge `-0.2551` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
