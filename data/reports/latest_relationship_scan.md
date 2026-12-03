# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T02:22:45.505757+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8193`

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

- `market_context_high->unknown_4h` score `311.9698` n `116` status `ready` deltaP `0.5625` edge `26.0004` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6568` n `116` status `ready` deltaP `30.6274` edge `0.1929` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3927` n `116` status `ready` deltaP `11.4289` edge `0.0025` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1455` n `116` status `ready` deltaP `13.5565` edge `0.4054` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.0266` n `116` status `ready` deltaP `8.2316` edge `-0.033` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.035` n `116` status `ready` deltaP `9.7508` edge `0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.137` n `116` status `ready` deltaP `18.8758` edge `0.0363` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2635` n `116` status `ready` deltaP `3.8913` edge `0.0048` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5983` n `116` status `ready` deltaP `-2.3952` edge `-0.0046` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6898` n `116` status `ready` deltaP `-4.9401` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9756` n `116` status `ready` deltaP `-7.1185` edge `-0.0149` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2653` n `116` status `ready` deltaP `-3.7735` edge `-0.044` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3628` n `116` status `ready` deltaP `-3.598` edge `0.0481` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4027` n `116` status `ready` deltaP `-10.0873` edge `0.022` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8993` n `116` status `ready` deltaP `-2.9594` edge `-0.0201` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9998` n `116` status `ready` deltaP `-12.3423` edge `0.0007` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5858` n `116` status `ready` deltaP `-8.4349` edge `-0.0198` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6747` n `116` status `ready` deltaP `-13.4987` edge `-0.0397` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.9529` n `116` status `ready` deltaP `3.2747` edge `0.3605` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-4.9763` n `116` status `ready` deltaP `-1.4667` edge `-0.2217` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
