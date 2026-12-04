# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T08:37:26.863631+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7014`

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

- `market_context_high->unknown_4h` score `238.9519` n `116` status `ready` deltaP `0.41` edge `19.9166` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1622` n `116` status `ready` deltaP `17.5108` edge `1.5624` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5371` n `116` status `ready` deltaP `37.7455` edge `0.2188` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.1307` n `116` status `ready` deltaP `10.8358` edge `0.2083` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.9607` n `116` status `ready` deltaP `17.3675` edge `0.6127` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4698` n `116` status `ready` deltaP `12.9259` edge `0.0024` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.4323` n `116` status `ready` deltaP `8.058` edge `0.035` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1347` n `116` status `ready` deltaP `22.0008` edge `0.0503` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0543` n `116` status `ready` deltaP `11.1228` edge `0.0038` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2993` n `116` status `ready` deltaP `2.5449` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5605` n `116` status `ready` deltaP `-2.994` edge `-0.0007` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.627` n `116` status `ready` deltaP `2.0906` edge `0.1045` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7396` n `116` status `ready` deltaP `-4.1245` edge `-0.0046` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8698` n `116` status `ready` deltaP `-2.4653` edge `0.0395` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.916` n `116` status `ready` deltaP `-2.0906` edge `-0.0107` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-0.9848` n `116` status `ready` deltaP `-0.8253` edge `0.0824` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8545` n `116` status `ready` deltaP `-11.1228` edge `0.0112` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0878` n `116` status `ready` deltaP `-4.6924` edge `0.0191` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1609` n `116` status `ready` deltaP `-12.4317` edge `-0.004` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1389` n `116` status `ready` deltaP `0.6166` edge `-0.1658` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
