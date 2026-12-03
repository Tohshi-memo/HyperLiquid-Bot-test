# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T09:37:47.383803+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8800`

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

- `market_context_high->unknown_4h` score `297.8189` n `116` status `ready` deltaP `1.1722` edge `24.8171` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.3908` n `116` status `ready` deltaP `35.6621` edge `0.2205` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.7859` n `116` status `ready` deltaP `13.5565` edge `0.4875` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4675` n `116` status `ready` deltaP `12.7762` edge `0.0031` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.4238` n `116` status `ready` deltaP `8.2316` edge `0.0001` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.1094` n `116` status `ready` deltaP `22.1744` edge `0.0459` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1025` n `116` status `ready` deltaP `11.885` edge `0.0049` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.2215` n `116` status `ready` deltaP `3.8913` edge `0.0083` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5423` n `116` status `ready` deltaP `-1.3473` edge `-0.0044` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6758` n `116` status `ready` deltaP `-4.6407` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9764` n `116` status `ready` deltaP `-6.9688` edge `-0.016` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0704` n `116` status `ready` deltaP `-2.101` edge `0.0756` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.2935` n `116` status `ready` deltaP `-8.258` edge `0.0238` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2981` n `116` status `ready` deltaP `-3.9232` edge `-0.0472` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1031` n `116` status `ready` deltaP `-13.7142` edge `-0.0034` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2797` n `116` status `ready` deltaP `-4.4838` edge `-0.0587` maxDD `-6.9605`
- `market_context_high->crypto_major_24h` score `-2.2895` n `116` status `ready` deltaP `8.3094` edge `0.6684` maxDD `-63.3858`
- `market_context_high->crypto_alt_1h` score `-2.4291` n `116` status `ready` deltaP `-8.1355` edge `-0.0017` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.97` n `116` status `ready` deltaP `-15.4805` edge `-0.0511` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-5.0111` n `116` status `ready` deltaP `-1.4667` edge `-0.2246` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
