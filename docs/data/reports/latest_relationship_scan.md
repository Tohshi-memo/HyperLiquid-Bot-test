# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T07:37:25.925686+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7332`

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

- `market_context_high->unknown_4h` score `218.5901` n `116` status `ready` deltaP `0.2576` edge `18.2208` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1458` n `116` status `ready` deltaP `17.5108` edge `1.5603` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5563` n `116` status `ready` deltaP `37.7455` edge `0.2204` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.9037` n `116` status `ready` deltaP `10.4885` edge `0.1917` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8794` n `116` status `ready` deltaP `17.2151` edge `0.6033` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4955` n `116` status `ready` deltaP `13.375` edge `0.0027` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.3455` n `116` status `ready` deltaP `7.3635` edge `0.0324` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1476` n `116` status `ready` deltaP `22.1744` edge `0.0508` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.074` n `116` status `ready` deltaP `11.4277` edge `0.0043` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2993` n `116` status `ready` deltaP `2.5449` edge `0.0008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5878` n `116` status `ready` deltaP `-3.4431` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6816` n `116` status `ready` deltaP `1.7912` edge `0.0995` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.7489` n `116` status `ready` deltaP `-4.2742` edge `-0.0048` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.8659` n `116` status `ready` deltaP `-2.4653` edge `0.04` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9729` n `116` status `ready` deltaP `-2.5397` edge `-0.015` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0411` n `116` status `ready` deltaP `-0.9777` edge `0.0762` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8679` n `116` status `ready` deltaP `-11.2752` edge `0.0105` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.1509` n `116` status `ready` deltaP `-5.1415` edge `0.014` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1959` n `116` status `ready` deltaP `-12.5841` edge `-0.0059` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1761` n `116` status `ready` deltaP `0.6166` edge `-0.1689` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
