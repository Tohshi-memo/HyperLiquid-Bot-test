# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T07:37:33.469497+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8304`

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

- `market_context_high->unknown_4h` score `192.4368` n `116` status `ready` deltaP `0.7149` edge `16.0383` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.897` n `116` status `ready` deltaP `29.7594` edge `0.2187` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2892` n `116` status `ready` deltaP `9.6325` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1694` n `116` status `ready` deltaP `7.6167` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3529` n `116` status `ready` deltaP `15.9244` edge `0.0283` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6493` n `116` status `ready` deltaP `-4.0419` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7456` n `116` status `ready` deltaP `-4.3413` edge `-0.0105` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9266` n `116` status `ready` deltaP `-6.0706` edge `-0.0156` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.1786` n `116` status `ready` deltaP `8.2212` edge `0.2712` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.2088` n `116` status `ready` deltaP `-2.7059` edge `-0.03` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3005` n `116` status `ready` deltaP `-3.025` edge `-0.0535` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6762` n `116` status `ready` deltaP `-4.9453` edge `0.0169` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7499` n `116` status `ready` deltaP `-14.0507` edge `0.0039` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0925` n `116` status `ready` deltaP `-13.1045` edge `-0.0061` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4874` n `116` status `ready` deltaP `-3.874` edge `-0.0894` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.6031` n `116` status `ready` deltaP `-11.9744` edge `-0.0439` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7699` n `116` status `ready` deltaP `-8.4349` edge `-0.0434` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.3244` n `116` status `ready` deltaP `-3.8973` edge `-0.2345` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.4277` n `116` status `ready` deltaP `0.5927` edge `-0.4366` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.7638` n `116` status `ready` deltaP `-4.6152` edge `-0.0398` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
