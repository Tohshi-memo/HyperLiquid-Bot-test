# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T14:07:38.711632+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7366`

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

- `market_context_high->unknown_4h` score `240.2492` n `116` status `ready` deltaP `0.41` edge `20.0247` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.8023` n `116` status `ready` deltaP `37.7455` edge `0.2409` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.4487` n `116` status `ready` deltaP `14.1663` edge `0.5684` maxDD `-24.836`
- `market_context_high->equity_24h` score `1.3166` n `116` status `ready` deltaP `8.2316` edge `0.0745` maxDD `-0.2397`
- `market_context_high->crypto_major_24h` score `0.6046` n `116` status `ready` deltaP `11.4344` edge `1.0186` maxDD `-63.3858`
- `market_context_high->fx_1h` score `0.5157` n `116` status `ready` deltaP `13.6744` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.169` n `116` status `ready` deltaP `13.1045` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1546` n `116` status `ready` deltaP `22.1744` edge `0.0517` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0934` n `116` status `ready` deltaP `4.4121` edge `0.0155` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4496` n `116` status `ready` deltaP `0.0` edge `-0.0015` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6805` n `116` status `ready` deltaP `-4.7904` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.9075` n `116` status `ready` deltaP `-1.2028` edge `0.0905` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.9959` n `116` status `ready` deltaP `-6.9688` edge `-0.0185` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1027` n `116` status `ready` deltaP `-5.819` edge `0.032` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2318` n `116` status `ready` deltaP `-3.4741` edge `-0.0417` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0112` n `116` status `ready` deltaP `-3.4167` edge `-0.0314` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0416` n `116` status `ready` deltaP `-12.9521` edge `-0.0006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3784` n `116` status `ready` deltaP `-7.8361` edge `0.0028` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1822` n `116` status `ready` deltaP `-17.1573` edge `-0.0576` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9283` n `116` status `ready` deltaP `-1.4667` edge `-0.2177` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
