# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T14:22:29.994041+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9083`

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

- `market_context_high->equity_24h` score `1.5612` n `65` status `ready` deltaP `15.2191` edge `0.0483` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.4428` n `65` status `ready` deltaP `13.3707` edge `0.008` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.3744` n `65` status `ready` deltaP `12.6149` edge `-0.0002` maxDD `-0.2158`
- `market_context_high->commodity_24h` score `0.3324` n `65` status `ready` deltaP `28.4669` edge `0.0085` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.2462` n `87` status `ready` deltaP `7.9204` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0235` n `85` status `ready` deltaP `5.4465` edge `0.0063` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3473` n `87` status `ready` deltaP `-0.7244` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.3731` n `85` status `ready` deltaP `2.8318` edge `0.0069` maxDD `-0.5561`
- `market_context_high->metal_1h` score `-0.3831` n `87` status `ready` deltaP `1.1735` edge `-0.0011` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6548` n `87` status `ready` deltaP `-4.0712` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.942` n `65` status `ready` deltaP `2.6362` edge `-0.0336` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.0706` n `87` status `ready` deltaP `-1.1683` edge `-0.0364` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1527` n `85` status `ready` deltaP `-13.5724` edge `-0.0107` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2882` n `87` status `ready` deltaP `-6.7709` edge `-0.0494` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.361` n `85` status `ready` deltaP `-22.0499` edge `0.0021` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-4.1554` n `85` status `ready` deltaP `-9.7812` edge `-0.0774` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.4013` n `85` status `ready` deltaP `-2.378` edge `-0.0713` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5272` n `87` status `ready` deltaP `-10.6253` edge `-0.1334` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.0764` n `85` status `ready` deltaP `-19.9157` edge `-0.4076` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.951` n `65` status `ready` deltaP `-30.9936` edge `-0.6053` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
