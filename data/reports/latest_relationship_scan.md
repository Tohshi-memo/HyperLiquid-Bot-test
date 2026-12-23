# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T17:52:38.174343+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10102`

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

- `market_context_high->metal_24h` score `-0.337` n `108` status `ready` deltaP `5.7871` edge `0.026` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4416` n `121` status `ready` deltaP `1.1555` edge `-0.0019` maxDD `-0.4086`
- `market_context_high->commodity_4h` score `-0.7821` n `118` status `ready` deltaP `4.4569` edge `-0.014` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.8005` n `121` status `ready` deltaP `-2.2814` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.843` n `118` status `ready` deltaP `3.2374` edge `0.0015` maxDD `-0.8265`
- `market_context_high->commodity_1h` score `-1.1008` n `121` status `ready` deltaP `-7.031` edge `-0.0172` maxDD `-1.8309`
- `market_context_high->index_4h` score `-1.5528` n `118` status `ready` deltaP `-12.2675` edge `-0.0096` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8638` n `121` status `ready` deltaP `-10.4803` edge `-0.0106` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.2919` n `108` status `ready` deltaP `-14.5834` edge `-0.0445` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3253` n `118` status `ready` deltaP `-5.5239` edge `-0.023` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.3017` n `108` status `ready` deltaP `-2.9513` edge `-0.119` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.9137` n `118` status `ready` deltaP `-17.3522` edge `-0.128` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.9908` n `108` status `ready` deltaP `-3.125` edge `-0.0173` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0432` n `118` status `ready` deltaP `0.3591` edge `-0.2134` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.9739` n `121` status `ready` deltaP `-16.253` edge `-0.1097` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.8909` n `121` status `ready` deltaP `-11.5999` edge `-0.1468` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.0949` n `121` status `ready` deltaP `-13.4025` edge `-0.179` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.3884` n `118` status `ready` deltaP `-4.5422` edge `-0.234` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.6145` n `108` status `ready` deltaP `-15.3935` edge `-0.4706` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.6602` n `108` status `ready` deltaP `-26.794` edge `-1.6346` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
