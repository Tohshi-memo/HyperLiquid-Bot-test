# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T15:07:36.069920+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7386`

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

- `market_context_high->unknown_4h` score `235.533` n `116` status `ready` deltaP `0.2576` edge `19.6327` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.8395` n `116` status `ready` deltaP `37.7455` edge `0.244` maxDD `-3.3879`
- `market_context_high->equity_24h` score `1.4198` n `116` status `ready` deltaP `8.2316` edge `0.0831` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `1.3531` n `116` status `ready` deltaP `13.709` edge `0.5592` maxDD `-24.836`
- `market_context_high->crypto_major_24h` score `1.0591` n `116` status `ready` deltaP `11.9552` edge `1.0734` maxDD `-63.3858`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1698` n `116` status `ready` deltaP `13.1045` edge `0.0054` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1617` n `116` status `ready` deltaP `22.1744` edge `0.0526` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0838` n `116` status `ready` deltaP `4.4121` edge `0.0163` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4301` n `116` status `ready` deltaP `0.2994` edge `-0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7077` n `116` status `ready` deltaP `-5.2395` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0045` n `116` status `ready` deltaP `-7.1185` edge `-0.0186` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0672` n `116` status `ready` deltaP `-5.3617` edge `0.0335` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.0751` n `116` status `ready` deltaP `-1.8016` edge `0.073` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3191` n `116` status `ready` deltaP `-4.0729` edge `-0.0489` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0527` n `116` status `ready` deltaP `-13.1045` edge `-0.001` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0678` n `116` status `ready` deltaP `-3.874` edge `-0.0356` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5359` n `116` status `ready` deltaP `-8.4349` edge `-0.0134` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.226` n `116` status `ready` deltaP `-17.6146` edge `-0.0582` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9091` n `116` status `ready` deltaP `-1.4667` edge `-0.2161` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
