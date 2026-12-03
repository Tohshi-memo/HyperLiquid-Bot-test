# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T22:22:29.220608+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7322`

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

- `market_context_high->unknown_4h` score `230.9177` n `116` status `ready` deltaP `0.2576` edge `19.2481` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7687` n `116` status `ready` deltaP `37.7455` edge `0.2381` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.5765` n `116` status `ready` deltaP `15.4275` edge `1.373` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9944` n `116` status `ready` deltaP `8.7524` edge `0.1275` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.0254` n `116` status `ready` deltaP `13.5565` edge `0.5182` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1734` n `116` status `ready` deltaP `22.1744` edge `0.0541` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1389` n `116` status `ready` deltaP `12.4947` edge `0.0055` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0418` n `116` status `ready` deltaP `4.4121` edge `0.0198` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.452` n `116` status `ready` deltaP `0.0` edge `-0.0018` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7163` n `116` status `ready` deltaP `-5.2395` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0091` n `116` status `ready` deltaP `-7.2682` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0237` n `116` status `ready` deltaP `-4.5995` edge `0.034` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.0659` n `116` status `ready` deltaP `-0.604` edge `0.0662` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.4281` n `116` status `ready` deltaP `-4.9349` edge `-0.0574` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0965` n `116` status `ready` deltaP `-13.2569` edge `-0.0056` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4209` n `116` status `ready` deltaP `-3.7216` edge `-0.0824` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.4409` n `116` status `ready` deltaP `-7.2373` edge `-0.0092` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1848` n `116` status `ready` deltaP `-17.3097` edge `-0.0568` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.7423` n `116` status `ready` deltaP `-1.4667` edge `-0.2022` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
