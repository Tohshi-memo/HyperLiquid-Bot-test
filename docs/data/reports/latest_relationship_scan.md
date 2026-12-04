# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T15:22:35.436756+00:00`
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

- `market_context_high->unknown_4h` score `271.2911` n `116` status `ready` deltaP `1.6296` edge `22.6034` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.6307` n `116` status `ready` deltaP `37.7455` edge `0.2266` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.1016` n `116` status `ready` deltaP `15.7747` edge `1.438` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.5049` n `116` status `ready` deltaP `10.4885` edge `0.2418` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.53` n `116` status `ready` deltaP `16.3004` edge `0.5646` maxDD `-24.836`
- `market_context_high->index_24h` score `0.8276` n `116` status `ready` deltaP `11.5302` edge `0.0448` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.462` n `116` status `ready` deltaP `12.7762` edge `0.0024` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0399` n `116` status `ready` deltaP `20.6119` edge `0.0474` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.0296` n `116` status `ready` deltaP `9.7508` edge `0.0022` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3071` n `116` status `ready` deltaP `2.3952` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6376` n `116` status `ready` deltaP `-4.3413` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7588` n `116` status `ready` deltaP `1.1924` edge `0.0936` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8768` n `116` status `ready` deltaP `-2.4653` edge `0.0386` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9655` n `116` status `ready` deltaP `-7.1185` edge `-0.0136` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0586` n `116` status `ready` deltaP `-3.4379` edge `-0.02` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.3596` n `116` status `ready` deltaP `-3.1118` edge `0.0496` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9897` n `116` status `ready` deltaP `-13.4094` edge `0.0091` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1821` n `116` status `ready` deltaP `-5.1415` edge `0.01` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7014` n `116` status `ready` deltaP `-15.6329` edge `-0.0277` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.741` n `116` status `ready` deltaP `2.0055` edge `-0.1419` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
