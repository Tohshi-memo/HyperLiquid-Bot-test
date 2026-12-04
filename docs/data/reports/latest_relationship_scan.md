# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T13:37:27.885636+00:00`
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

- `market_context_high->unknown_4h` score `265.1783` n `116` status `ready` deltaP `1.6296` edge `22.094` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.5707` n `116` status `ready` deltaP `37.7455` edge `0.2216` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.1866` n `116` status `ready` deltaP `15.7747` edge `1.4489` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.1711` n `116` status `ready` deltaP `10.1413` edge `0.2163` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.6682` n `116` status `ready` deltaP `16.4529` edge `0.5813` maxDD `-24.836`
- `market_context_high->index_24h` score `0.6848` n `116` status `ready` deltaP `10.3149` edge `0.041` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.5033` n `116` status `ready` deltaP `13.5247` edge `0.0027` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1018` n `116` status `ready` deltaP `21.6535` edge `0.0484` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.033` n `116` status `ready` deltaP `10.8179` edge `0.0031` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3235` n `116` status `ready` deltaP `2.0958` edge `0.0007` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6469` n `116` status `ready` deltaP `-4.491` edge `-0.0018` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7089` n `116` status `ready` deltaP `1.3421` edge `0.099` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.8774` n `116` status `ready` deltaP `-6.0706` edge `-0.0093` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8784` n `116` status `ready` deltaP `-2.4653` edge `0.0384` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.0765` n `116` status `ready` deltaP `-3.5876` edge `-0.0213` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4402` n `116` status `ready` deltaP `-3.4167` edge `0.0413` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9968` n `116` status `ready` deltaP `-13.4094` edge `0.0082` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1408` n `116` status `ready` deltaP `-4.9918` edge `0.0143` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5396` n `116` status `ready` deltaP `-14.8707` edge `-0.0193` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.8934` n `116` status `ready` deltaP `0.7902` edge `-0.1465` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
