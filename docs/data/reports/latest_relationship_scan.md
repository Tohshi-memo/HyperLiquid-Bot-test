# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T17:52:33.130965+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6783`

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

- `market_context_high->unknown_4h` score `300.4127` n `116` status `ready` deltaP `1.6296` edge `25.0302` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7867` n `116` status `ready` deltaP `37.7455` edge `0.2396` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.554` n `116` status `ready` deltaP `15.7747` edge `1.496` maxDD `-63.3858`
- `market_context_high->equity_24h` score `4.4478` n `116` status `ready` deltaP `12.2246` edge `0.3088` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.773` n `116` status `ready` deltaP `16.7578` edge `0.5927` maxDD `-24.836`
- `market_context_high->index_24h` score `1.0438` n `116` status `ready` deltaP `13.0927` edge `0.0524` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4122` n `116` status `ready` deltaP `11.878` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.019` n `116` status `ready` deltaP `19.5702` edge `0.0468` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1158` n `116` status `ready` deltaP `8.2264` edge `0.0013` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3383` n `116` status `ready` deltaP `1.9461` edge `-0.0002` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6197` n `116` status `ready` deltaP `-4.0419` edge `-0.0013` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6808` n `116` status `ready` deltaP `1.7912` edge `0.0996` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8366` n `116` status `ready` deltaP `-1.8556` edge `0.0397` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9912` n `116` status `ready` deltaP `-7.4179` edge `-0.0149` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0399` n `116` status `ready` deltaP `-3.1385` edge `-0.0196` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.1259` n `116` status `ready` deltaP `-1.5875` edge `0.0694` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.9036` n `116` status `ready` deltaP `-12.0374` edge `0.011` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0598` n `116` status `ready` deltaP `-4.0936` edge `0.0187` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8082` n `116` status `ready` deltaP `-15.6329` edge `-0.0366` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6223` n `116` status `ready` deltaP `2.8736` edge `-0.1378` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
