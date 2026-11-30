# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T09:07:28.795931+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8702`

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

- `market_context_high->equity_24h` score `5.0326` n `73` status `ready` deltaP `17.2422` edge `0.3241` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.6058` n `73` status `ready` deltaP `30.3819` edge `0.0146` maxDD `0.0`
- `market_context_high->index_24h` score `1.0151` n `73` status `ready` deltaP `14.638` edge `0.0397` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3017` n `92` status `ready` deltaP `9.366` edge `0.0003` maxDD `-0.2578`
- `market_context_high->fx_24h` score `0.0229` n `73` status `ready` deltaP `8.7495` edge `-0.0063` maxDD `-0.9274`
- `market_context_high->commodity_1h` score `-0.4026` n `92` status `ready` deltaP `-1.9461` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5792` n `92` status `ready` deltaP `-1.2757` edge `-0.0075` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6495` n `92` status `ready` deltaP `-3.9703` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8909` n `92` status `ready` deltaP `-4.5002` edge `-0.0106` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9311` n `92` status `ready` deltaP `-0.6893` edge `-0.0062` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9817` n `73` status `ready` deltaP `3.5816` edge `-0.045` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5097` n `92` status `ready` deltaP `-15.065` edge `0.0414` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9525` n `92` status `ready` deltaP `-10.6376` edge `-0.0046` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9862` n `92` status `ready` deltaP `-4.4804` edge `-0.0211` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.0173` n `92` status `ready` deltaP `-3.7425` edge `-0.0501` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3205` n `92` status `ready` deltaP `-8.6957` edge `-0.0407` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0323` n `92` status `ready` deltaP `2.0347` edge `0.0748` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5675` n `92` status `ready` deltaP `-13.3494` edge `-0.1186` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1993` n `92` status `ready` deltaP `-13.6003` edge `-0.2894` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.158` n `73` status `ready` deltaP `-23.2782` edge `-0.258` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
