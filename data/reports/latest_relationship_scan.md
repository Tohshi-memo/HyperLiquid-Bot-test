# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T11:37:27.677571+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6783`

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

- `market_context_high->unknown_4h` score `264.9537` n `116` status `ready` deltaP `1.4771` edge `22.0763` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.8012` n `116` status `ready` deltaP `16.99` edge `1.5196` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5287` n `116` status `ready` deltaP `37.7455` edge `0.2181` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.2608` n `116` status `ready` deltaP `10.6621` edge `0.2203` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.977` n `116` status `ready` deltaP `17.3675` edge `0.6148` maxDD `-24.836`
- `market_context_high->index_24h` score `0.5823` n `116` status `ready` deltaP `9.2733` edge `0.0394` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5118` n `116` status `ready` deltaP `13.6744` edge `0.0028` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1179` n `116` status `ready` deltaP `21.8272` edge `0.0493` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.044` n `116` status `ready` deltaP `10.9703` edge `0.0035` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3133` n `116` status `ready` deltaP `2.2455` edge `0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6298` n `116` status `ready` deltaP `-4.1916` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6473` n `116` status `ready` deltaP `1.7912` edge `0.1039` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8167` n `116` status `ready` deltaP `-5.3221` edge `-0.0065` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8792` n `116` status `ready` deltaP `-2.4653` edge `0.0383` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0492` n `116` status `ready` deltaP `-3.2882` edge `-0.0198` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.241` n `116` status `ready` deltaP `-2.1972` edge `0.0587` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9383` n `116` status `ready` deltaP `-12.4947` edge `0.0096` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.119` n `116` status `ready` deltaP `-4.9918` edge `0.0171` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.3569` n `116` status `ready` deltaP `-13.6512` edge `-0.0122` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.0249` n `116` status `ready` deltaP `0.6166` edge `-0.1563` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
