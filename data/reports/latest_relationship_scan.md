# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T07:52:29.285534+00:00`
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

- `market_context_high->unknown_4h` score `221.8733` n `116` status `ready` deltaP `0.2576` edge `18.4944` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1473` n `116` status `ready` deltaP `17.5108` edge `1.5605` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5503` n `116` status `ready` deltaP `37.7455` edge `0.2199` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.9716` n `116` status `ready` deltaP `10.6621` edge `0.1962` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.9123` n `116` status `ready` deltaP `17.3675` edge `0.6065` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4869` n `116` status `ready` deltaP `13.2253` edge `0.0026` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.3678` n `116` status `ready` deltaP `7.5371` edge `0.0331` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1468` n `116` status `ready` deltaP `22.1744` edge `0.0507` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0653` n `116` status `ready` deltaP `11.2752` edge `0.0042` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2993` n `116` status `ready` deltaP `2.5449` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5784` n `116` status `ready` deltaP `-3.2934` edge `-0.001` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6645` n `116` status `ready` deltaP `1.9409` edge `0.1007` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7396` n `116` status `ready` deltaP `-4.1245` edge `-0.0046` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8667` n `116` status `ready` deltaP `-2.4653` edge `0.0399` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9549` n `116` status `ready` deltaP `-2.39` edge `-0.0137` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0129` n `116` status `ready` deltaP `-0.8253` edge `0.0788` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8576` n `116` status `ready` deltaP `-11.1228` edge `0.0108` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1299` n `116` status `ready` deltaP `-4.9918` edge `0.0157` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1729` n `116` status `ready` deltaP `-12.4317` edge `-0.005` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1629` n `116` status `ready` deltaP `0.6166` edge `-0.1678` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
