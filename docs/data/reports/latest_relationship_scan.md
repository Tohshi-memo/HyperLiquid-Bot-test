# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T18:07:41.483661+00:00`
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

- `market_context_high->metal_24h` score `-0.3292` n `108` status `ready` deltaP `5.7871` edge `0.027` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4767` n `122` status `ready` deltaP `0.7559` edge `-0.002` maxDD `-0.421`
- `market_context_high->commodity_4h` score `-0.7806` n `118` status `ready` deltaP `4.4569` edge `-0.0138` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.7856` n `122` status `ready` deltaP `-2.0246` edge `-0.0056` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.8423` n `118` status `ready` deltaP `3.2374` edge `0.0016` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.552` n `118` status `ready` deltaP `-12.2675` edge `-0.0095` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7623` n `122` status `ready` deltaP `-7.22` edge `-0.0172` maxDD `-1.855`
- `market_context_high->index_1h` score `-1.8218` n `122` status `ready` deltaP `-9.9858` edge `-0.0104` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.2857` n `108` status `ready` deltaP `-14.5834` edge `-0.0437` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3253` n `118` status `ready` deltaP `-5.5239` edge `-0.023` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.2638` n `108` status `ready` deltaP `-2.7777` edge `-0.117` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.9075` n `118` status `ready` deltaP `-17.3522` edge `-0.1272` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.992` n `108` status `ready` deltaP `-3.125` edge `-0.0174` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0354` n `118` status `ready` deltaP `0.3591` edge `-0.2124` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.8967` n `122` status `ready` deltaP `-15.8879` edge `-0.1057` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.8159` n `122` status `ready` deltaP `-11.2619` edge `-0.1428` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.014` n `122` status `ready` deltaP `-13.0509` edge `-0.1746` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.38` n `118` status `ready` deltaP `-4.5422` edge `-0.2333` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.5513` n `108` status `ready` deltaP `-15.3935` edge `-0.4625` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.5702` n `108` status `ready` deltaP `-26.794` edge `-1.6271` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
