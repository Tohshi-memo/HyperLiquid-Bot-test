# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T04:37:38.485371+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7343`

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

- `market_context_high->unknown_4h` score `211.2509` n `116` status `ready` deltaP `0.2576` edge `17.6092` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `4.9945` n `116` status `ready` deltaP `17.5108` edge `1.5409` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.6499` n `116` status `ready` deltaP `37.7455` edge `0.2282` maxDD `-3.3879`
- `market_context_high->equity_24h` score `2.3869` n `116` status `ready` deltaP `9.9677` edge `0.1521` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.5217` n `116` status `ready` deltaP `15.6907` edge `0.5676` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5469` n `116` status `ready` deltaP `14.2732` edge `0.0033` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1593` n `116` status `ready` deltaP `22.1744` edge `0.0523` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1571` n `116` status `ready` deltaP `12.7996` edge `0.0058` maxDD `-1.3462`
- `market_context_high->index_24h` score `0.1468` n `116` status `ready` deltaP `5.9746` edge `0.0251` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.2986` n `116` status `ready` deltaP `2.5449` edge `0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5909` n `116` status `ready` deltaP `-3.4431` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.7751` n `116` status `ready` deltaP `0.893` edge `0.0935` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8573` n `116` status `ready` deltaP `-2.4653` edge `0.0411` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.8626` n `116` status `ready` deltaP `-5.7712` edge `-0.0094` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0539` n `116` status `ready` deltaP `-2.9888` edge `-0.0224` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.5749` n `116` status `ready` deltaP `-2.1972` edge `0.0159` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9495` n `116` status `ready` deltaP `-11.885` edge `0.0041` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2032` n `116` status `ready` deltaP `-5.5906` edge `0.0103` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.5111` n `116` status `ready` deltaP `-14.1085` edge `-0.022` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.3629` n `116` status `ready` deltaP `0.0958` edge `-0.181` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
