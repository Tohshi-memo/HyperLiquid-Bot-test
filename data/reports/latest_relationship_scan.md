# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T00:52:37.624195+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8114`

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

- `market_context_high->unknown_4h` score `309.2712` n `116` status `ready` deltaP `0.7149` edge `25.7745` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6249` n `116` status `ready` deltaP `30.4538` edge `0.1914` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3826` n `116` status `ready` deltaP `11.2792` edge `0.0022` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.047` n `116` status `ready` deltaP `8.2316` edge `-0.0313` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `0.0349` n `116` status `ready` deltaP `12.7944` edge `0.3963` maxDD `-24.836`
- `market_context_high->fx_4h` score `-0.0484` n `116` status `ready` deltaP `9.5984` edge `0.0008` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.175` n `116` status `ready` deltaP `18.3549` edge `0.0349` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2846` n `116` status `ready` deltaP `3.7177` edge `0.0042` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6061` n `116` status `ready` deltaP `-2.5449` edge `-0.0046` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6524` n `116` status `ready` deltaP `-4.3413` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9694` n `116` status `ready` deltaP `-6.9688` edge `-0.0151` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.192` n `116` status `ready` deltaP `-3.3244` edge `-0.0376` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3674` n `116` status `ready` deltaP `-3.598` edge `0.0475` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4509` n `116` status `ready` deltaP `-10.8495` edge `0.0209` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8602` n `116` status `ready` deltaP `-2.807` edge `-0.0161` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9792` n `116` status `ready` deltaP `-12.0374` edge `0.0013` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5819` n `116` status `ready` deltaP `-8.4349` edge `-0.0193` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7413` n `116` status `ready` deltaP `-13.9561` edge `-0.0422` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8791` n `116` status `ready` deltaP `-1.4667` edge `-0.2136` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.1428` n `116` status `ready` deltaP `2.233` edge `0.3431` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
