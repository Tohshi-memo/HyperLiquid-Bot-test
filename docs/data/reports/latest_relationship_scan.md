# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T22:52:25.382064+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7964`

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

- `market_context_high->unknown_4h` score `303.3624` n `116` status `ready` deltaP `0.7149` edge `25.2821` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6321` n `116` status `ready` deltaP `30.4538` edge `0.192` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3748` n `116` status `ready` deltaP `11.1295` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0302` n `116` status `ready` deltaP `9.9033` edge `0.0011` maxDD `-1.3462`
- `market_context_high->equity_24h` score `-0.1413` n `116` status `ready` deltaP `7.3635` edge `-0.0412` maxDD `-0.2397`
- `market_context_high->fx_24h` score `-0.2197` n `116` status `ready` deltaP `17.6605` edge `0.0338` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.2648` n `116` status `ready` deltaP `11.5748` edge `0.366` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.3907` n `116` status `ready` deltaP `2.676` edge `0.0023` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6419` n `116` status `ready` deltaP `-3.1437` edge `-0.0052` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6906` n `116` status `ready` deltaP `-4.9401` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9997` n `116` status `ready` deltaP `-7.4179` edge `-0.016` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2965` n `116` status `ready` deltaP `-3.9232` edge `-0.047` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.4571` n `116` status `ready` deltaP `-4.0471` edge `0.039` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4919` n `116` status `ready` deltaP `-11.4592` edge `0.0197` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.059` n `116` status `ready` deltaP `-13.2569` edge `-0.0008` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.11` n `116` status `ready` deltaP `-4.0265` edge `-0.04` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7043` n `116` status `ready` deltaP `-9.1834` edge `-0.03` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8952` n `116` status `ready` deltaP `-15.1756` edge `-0.0469` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6559` n `116` status `ready` deltaP `-0.2514` edge `-0.2031` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.4275` n `116` status `ready` deltaP `1.0177` edge `0.3147` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
