# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T17:07:31.571305+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7828`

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

- `market_context_high->unknown_4h` score `103.5704` n `116` status `ready` deltaP `0.41` edge `8.6348` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.6339` n `92` status `ready` deltaP `27.0607` edge `0.0481` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4519` n `116` status `ready` deltaP `12.6265` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0975` n `116` status `ready` deltaP `8.6838` edge `0.0006` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.621` n `116` status `ready` deltaP `-2.3952` edge `-0.0075` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6338` n `116` status `ready` deltaP `-3.8922` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8969` n `116` status `ready` deltaP `-5.9209` edge `-0.0128` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9569` n `116` status `ready` deltaP `9.4407` edge `0.2915` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.9603` n `92` status `ready` deltaP `7.9786` edge `0.0034` maxDD `-5.0429`
- `market_context_high->index_24h` score `-1.1241` n `92` status `ready` deltaP `-0.7171` edge `-0.0362` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2584` n `116` status `ready` deltaP `-3.025` edge `-0.0481` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5182` n `116` status `ready` deltaP `-11.1544` edge `0.0143` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6465` n `116` status `ready` deltaP `-5.2447` edge `0.0227` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8357` n `116` status `ready` deltaP `-9.1411` edge `0.0004` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0222` n `116` status `ready` deltaP `-2.5021` edge `-0.0389` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.452` n `116` status `ready` deltaP `-11.0597` edge `-0.0374` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8416` n `116` status `ready` deltaP `-9.0337` edge `-0.0486` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.2412` n `92` status `ready` deltaP `-11.4885` edge `-0.2857` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8758` n `116` status `ready` deltaP `-4.1579` edge `-0.0572` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.9222` n `92` status `ready` deltaP `1.8871` edge `-0.6531` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
