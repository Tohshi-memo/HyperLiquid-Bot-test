# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T06:37:25.103078+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7332`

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

- `market_context_high->unknown_4h` score `207.8477` n `116` status `ready` deltaP `0.2576` edge `17.3256` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1598` n `116` status `ready` deltaP `17.5108` edge `1.5621` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5863` n `116` status `ready` deltaP `37.7455` edge `0.2229` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.7465` n `116` status `ready` deltaP `10.4885` edge `0.1786` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.7886` n `116` status `ready` deltaP `16.7578` edge `0.5947` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5297` n `116` status `ready` deltaP `13.9738` edge `0.0031` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.275` n `116` status `ready` deltaP `6.8427` edge `0.03` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1507` n `116` status `ready` deltaP `22.1744` edge `0.0512` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1096` n `116` status `ready` deltaP `12.0374` edge `0.0048` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.29` n `116` status `ready` deltaP `2.6946` edge `0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5777` n `116` status `ready` deltaP `-3.2934` edge `-0.0009` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6972` n `116` status `ready` deltaP `1.6415` edge `0.0985` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7692` n `116` status `ready` deltaP `-4.5736` edge `-0.0054` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8573` n `116` status `ready` deltaP `-2.4653` edge `0.0411` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9549` n `116` status `ready` deltaP `-2.39` edge `-0.0137` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1452` n `116` status `ready` deltaP `-1.435` edge `0.0659` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8851` n `116` status `ready` deltaP `-11.4277` edge `0.0093` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1408` n `116` status `ready` deltaP `-4.9918` edge `0.0143` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.2599` n `116` status `ready` deltaP `-12.889` edge `-0.0092` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.2313` n `116` status `ready` deltaP `0.6166` edge `-0.1735` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
