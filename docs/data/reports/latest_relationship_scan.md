# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T02:07:27.906612+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7334`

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

- `market_context_high->unknown_4h` score `218.3657` n `116` status `ready` deltaP `0.2576` edge `18.2021` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7135` n `116` status `ready` deltaP `37.7455` edge `0.2335` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.4867` n `116` status `ready` deltaP `17.5108` edge `1.4758` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9368` n `116` status `ready` deltaP `8.7524` edge `0.1227` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1671` n `116` status `ready` deltaP `14.1663` edge `0.5323` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5399` n `116` status `ready` deltaP `14.1235` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1734` n `116` status `ready` deltaP `22.1744` edge `0.0541` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1586` n `116` status `ready` deltaP `12.7996` edge `0.006` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0382` n `116` status `ready` deltaP `4.4121` edge `0.0201` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3741` n `116` status `ready` deltaP `1.3473` edge `-0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6921` n `116` status `ready` deltaP `-4.9401` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9162` n `116` status `ready` deltaP `0.1445` edge `0.0804` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.9426` n `116` status `ready` deltaP `-3.6849` edge `0.0383` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9561` n `116` status `ready` deltaP `-6.9688` edge `-0.0134` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3439` n `116` status `ready` deltaP `-4.4858` edge `-0.0496` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0527` n `116` status `ready` deltaP `-13.1045` edge `-0.001` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0714` n `116` status `ready` deltaP `-3.7216` edge `-0.0376` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.2873` n `116` status `ready` deltaP `-6.1894` edge `0.0035` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7698` n `116` status `ready` deltaP `-15.6329` edge `-0.0334` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5827` n `116` status `ready` deltaP `-1.4667` edge `-0.1889` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
