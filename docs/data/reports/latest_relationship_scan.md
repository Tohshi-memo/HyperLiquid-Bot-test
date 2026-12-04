# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T15:07:28.773232+00:00`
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

- `market_context_high->unknown_4h` score `268.2719` n `116` status `ready` deltaP `1.6296` edge `22.3518` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6187` n `116` status `ready` deltaP `37.7455` edge `0.2256` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.0364` n `116` status `ready` deltaP `15.6011` edge `1.4308` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.383` n `116` status `ready` deltaP `10.3149` edge `0.2328` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.4932` n `116` status `ready` deltaP `16.148` edge `0.5609` maxDD `-24.836`
- `market_context_high->index_24h` score `0.803` n `116` status `ready` deltaP `11.3566` edge `0.0439` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4698` n `116` status `ready` deltaP `12.9259` edge `0.0024` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0399` n `116` status `ready` deltaP `20.6119` edge `0.0474` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0208` n `116` status `ready` deltaP `9.9033` edge `0.0023` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3071` n `116` status `ready` deltaP `2.3952` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6485` n `116` status `ready` deltaP `-4.491` edge `-0.002` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8032` n `116` status `ready` deltaP `1.0427` edge `0.0889` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9553` n `116` status `ready` deltaP `-6.9688` edge `-0.0133` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0983` n `116` status `ready` deltaP `-3.5876` edge `-0.0241` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4096` n `116` status `ready` deltaP `-3.2643` edge `0.0442` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0008` n `116` status `ready` deltaP `-13.5618` edge `0.0087` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.218` n `116` status `ready` deltaP `-5.2912` edge `0.0064` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6882` n `116` status `ready` deltaP `-15.6329` edge `-0.0266` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.7656` n `116` status `ready` deltaP `1.8319` edge `-0.1428` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
