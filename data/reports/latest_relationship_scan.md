# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T11:52:27.051160+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9059`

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

- `market_context_high->equity_24h` score `0.935` n `56` status `ready` deltaP `12.252` edge `0.0159` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3202` n `56` status `ready` deltaP `28.4722` edge `0.0069` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.2754` n `56` status `ready` deltaP `11.0367` edge `0.0021` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2384` n `87` status `ready` deltaP `7.7707` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.137` n `75` status `ready` deltaP `6.5711` edge `0.0072` maxDD `-0.1673`
- `market_context_high->index_24h` score `0.1` n `56` status `ready` deltaP `9.995` edge `-0.0056` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3333` n `87` status `ready` deltaP `-0.425` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3481` n `87` status `ready` deltaP `1.7723` edge `-0.0006` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.3939` n `75` status `ready` deltaP `2.3049` edge `0.0065` maxDD `-0.4564`
- `market_context_high->metal_24h` score `-0.4403` n `56` status `ready` deltaP `6.6221` edge `-0.0255` maxDD `-1.0079`
- `market_context_high->index_1h` score `-0.6361` n `87` status `ready` deltaP `-3.7718` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-0.9848` n `87` status `ready` deltaP `-0.4198` edge `-0.0304` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.1721` n `87` status `ready` deltaP `-6.1721` edge `-0.0385` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.1901` n `75` status `ready` deltaP `-18.9126` edge `0.0031` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6728` n `75` status `ready` deltaP `-17.0101` edge `-0.1538` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1005` n `75` status `ready` deltaP `-21.8862` edge `-0.021` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3161` n `87` status `ready` deltaP `-9.7271` edge `-0.1218` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-9.1715` n `75` status `ready` deltaP `-9.1972` edge `-0.2308` maxDD `-24.4411`
- `market_context_high->crypto_alt_4h` score `-18.8785` n `75` status `ready` deltaP `-28.4735` edge `-0.5877` maxDD `-52.3212`
- `market_context_high->crypto_major_24h` score `-23.4128` n `56` status `ready` deltaP `-36.2847` edge `-0.7574` maxDD `-59.8083`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
