# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T20:22:36.503111+00:00`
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

- `market_context_high->unknown_4h` score `299.0291` n `116` status `ready` deltaP `1.6296` edge `24.9149` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.1267` n `116` status `ready` deltaP `12.7455` edge `0.3619` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `4.9987` n `116` status `ready` deltaP `38.2663` edge `0.2538` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.8816` n `116` status `ready` deltaP `15.7747` edge `1.538` maxDD `-63.3858`
- `market_context_high->crypto_major_4h` score `2.0383` n `116` status `ready` deltaP `16.9102` edge `0.6257` maxDD `-24.836`
- `market_context_high->index_24h` score `1.1695` n `116` status `ready` deltaP `13.6135` edge `0.0594` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4363` n `116` status `ready` deltaP `12.3271` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1034` n `116` status `ready` deltaP `18.0077` edge `0.0464` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1729` n `116` status `ready` deltaP `7.1594` edge `0.0011` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3204` n `116` status `ready` deltaP `2.2455` edge `0.0001` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5662` n `116` status `ready` deltaP `2.39` edge `0.1103` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5932` n `116` status `ready` deltaP `-3.5928` edge `-0.0009` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8009` n `116` status `ready` deltaP `-1.2458` edge `0.0402` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9616` n `116` status `ready` deltaP `-6.9688` edge `-0.0141` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9799` n `116` status `ready` deltaP `-2.5397` edge `-0.0159` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1225` n `116` status `ready` deltaP `-1.2826` edge `0.0678` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8585` n `116` status `ready` deltaP `-11.2752` edge `0.0117` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.9522` n `116` status `ready` deltaP `-3.3451` edge `0.0275` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8262` n `116` status `ready` deltaP `-15.6329` edge `-0.0381` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.5904` n `116` status `ready` deltaP `3.0472` edge `-0.1363` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
