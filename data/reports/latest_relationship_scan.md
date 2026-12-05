# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T07:22:27.486852+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6628`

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

- `market_context_high->unknown_4h` score `642.3765` n `85` status `ready` deltaP `2.482` edge `53.5215` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `33.3142` n `85` status `ready` deltaP `35.2676` edge `2.9695` maxDD `-26.6081`
- `market_context_high->equity_24h` score `14.5565` n `85` status `ready` deltaP `23.5927` edge `1.0754` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `9.8531` n `85` status `ready` deltaP `29.8672` edge `1.9571` maxDD `-62.4395`
- `market_context_high->crypto_major_4h` score `9.5577` n `85` status `ready` deltaP `33.6549` edge `1.1476` maxDD `-7.7294`
- `market_context_high->commodity_24h` score `6.9007` n `85` status `ready` deltaP `41.6116` edge `0.39` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.9588` n `85` status `ready` deltaP `28.125` edge `0.1424` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.6967` n `85` status `ready` deltaP `17.0122` edge `0.7522` maxDD `-21.6672`
- `market_context_high->equity_4h` score `0.8279` n `85` status `ready` deltaP `8.7178` edge `0.1964` maxDD `-3.8707`
- `market_context_high->crypto_major_1h` score `0.5721` n `85` status `ready` deltaP `5.1004` edge `0.1879` maxDD `-9.2181`
- `market_context_high->fx_1h` score `0.4515` n `85` status `ready` deltaP `12.6946` edge `0.0016` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.0865` n `85` status `ready` deltaP `3.7428` edge `0.0585` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.0834` n `85` status `ready` deltaP `9.8673` edge `-0.0022` maxDD `-1.3089`
- `market_context_high->crypto_alt_1h` score `-0.1948` n `85` status `ready` deltaP `-1.5094` edge `0.1403` maxDD `-8.7503`
- `market_context_high->commodity_1h` score `-0.2115` n `85` status `ready` deltaP `4.1599` edge `0.0013` maxDD `-1.1581`
- `market_context_high->index_4h` score `-0.3044` n `85` status `ready` deltaP `-1.0419` edge `0.03` maxDD `-0.2997`
- `market_context_high->fx_24h` score `-0.4201` n `85` status `ready` deltaP `16.2888` edge `0.0361` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.4216` n `85` status `ready` deltaP `-1.5287` edge `0.0014` maxDD `-0.2873`
- `market_context_high->equity_1h` score `-0.8949` n `85` status `ready` deltaP `-3.7742` edge `-0.0047` maxDD `-3.1228`
- `market_context_high->metal_1h` score `-1.7133` n `85` status `ready` deltaP `-9.5932` edge `-0.0163` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
