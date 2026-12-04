# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T15:37:30.836676+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6771`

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

- `market_context_high->unknown_4h` score `274.3283` n `116` status `ready` deltaP `1.6296` edge `22.8565` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6391` n `116` status `ready` deltaP `37.7455` edge `0.2273` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.1484` n `116` status `ready` deltaP `15.7747` edge `1.444` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.6112` n `116` status `ready` deltaP `10.6621` edge `0.2495` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.5559` n `116` status `ready` deltaP `16.4529` edge `0.5669` maxDD `-24.836`
- `market_context_high->index_24h` score `0.8523` n `116` status `ready` deltaP `11.7038` edge `0.0457` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4612` n `116` status `ready` deltaP `12.7762` edge `0.0023` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0391` n `116` status `ready` deltaP `20.6119` edge `0.0473` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0383` n `116` status `ready` deltaP `9.5984` edge `0.0021` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3079` n `116` status `ready` deltaP `2.3952` edge `0.0007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6283` n `116` status `ready` deltaP `-4.1916` edge `-0.0014` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.733` n `116` status `ready` deltaP `1.3421` edge `0.0959` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8753` n `116` status `ready` deltaP `-2.4653` edge `0.0388` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9748` n `116` status `ready` deltaP `-7.2682` edge `-0.0138` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0321` n `116` status `ready` deltaP `-3.2882` edge `-0.0176` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.3204` n `116` status `ready` deltaP `-2.9594` edge `0.0536` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9795` n `116` status `ready` deltaP `-13.2569` edge `0.0094` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1588` n `116` status `ready` deltaP `-4.9918` edge `0.012` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7134` n `116` status `ready` deltaP `-15.6329` edge `-0.0287` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.7199` n `116` status `ready` deltaP `2.1791` edge `-0.1413` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
