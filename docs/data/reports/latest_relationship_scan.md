# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T14:07:33.719340+00:00`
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

- `market_context_high->unknown_4h` score `265.1663` n `116` status `ready` deltaP `1.6296` edge `22.093` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.5887` n `116` status `ready` deltaP `37.7455` edge `0.2231` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.0684` n `116` status `ready` deltaP `15.6011` edge `1.4349` maxDD `-63.3858`
- `market_context_high->equity_24h` score `3.1465` n `116` status `ready` deltaP `9.9677` edge `0.2154` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.547` n `116` status `ready` deltaP `16.148` edge `0.5678` maxDD `-24.836`
- `market_context_high->index_24h` score `0.7186` n `116` status `ready` deltaP `10.6621` edge `0.0415` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4947` n `116` status `ready` deltaP `13.375` edge `0.0026` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.0806` n `116` status `ready` deltaP `21.3063` edge `0.048` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0155` n `116` status `ready` deltaP `10.513` edge `0.0029` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3056` n `116` status `ready` deltaP `2.3952` edge `0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6664` n `116` status `ready` deltaP `-4.7904` edge `-0.0023` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7837` n `116` status `ready` deltaP `1.0427` edge `0.0914` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8768` n `116` status `ready` deltaP `-2.4653` edge `0.0386` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9086` n `116` status `ready` deltaP `-6.37` edge `-0.0113` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.142` n `116` status `ready` deltaP `-3.887` edge `-0.0277` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.4966` n `116` status `ready` deltaP `-3.7216` edge `0.0361` maxDD `-6.9193`
- `market_context_high->index_4h` score `-2.0157` n `116` status `ready` deltaP `-13.7142` edge `0.0078` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1946` n `116` status `ready` deltaP `-5.2912` edge `0.0094` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5964` n `116` status `ready` deltaP `-15.1756` edge `-0.022` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.8536` n `116` status `ready` deltaP `1.1375` edge `-0.1455` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
