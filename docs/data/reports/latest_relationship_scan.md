# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T17:07:29.912104+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3986`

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

- `market_context_high->unknown_4h` score `739.7465` n `58` status `ready` deltaP `2.0869` edge `61.6383` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `62.2095` n `58` status `ready` deltaP `65.1042` edge `4.7501` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.371` n `58` status `ready` deltaP `62.8472` edge `4.0286` maxDD `0.0`
- `market_context_high->equity_24h` score `25.4108` n `58` status `ready` deltaP `34.375` edge `1.8884` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.382` n `58` status `ready` deltaP `49.9737` edge `1.674` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.47` n `58` status `ready` deltaP `43.8761` edge `1.3077` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.8474` n `58` status `ready` deltaP `41.8103` edge `0.5509` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.4594` n `58` status `ready` deltaP `34.9769` edge `0.4163` maxDD `-1.229`
- `market_context_high->index_24h` score `5.4749` n `58` status `ready` deltaP `34.8958` edge `0.2236` maxDD `0.0`
- `market_context_high->index_4h` score `2.0022` n `58` status `ready` deltaP `21.0786` edge `0.054` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8536` n `58` status `ready` deltaP `9.8854` edge `0.2961` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5295` n `58` status `ready` deltaP `8.3884` edge `0.2399` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.2368` n `58` status `ready` deltaP `13.052` edge `0.0923` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2986` n `58` status `ready` deltaP `9.8131` edge `0.0012` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.1` n `58` status `ready` deltaP `4.7285` edge `0.0052` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.2019` n `58` status `ready` deltaP `4.1193` edge `0.0028` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.4052` n `58` status `ready` deltaP `3.2315` edge `0.0286` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4703` n `58` status `ready` deltaP `5.9451` edge `-0.0083` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.5744` n `58` status `ready` deltaP `12.8352` edge `0.0205` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7112` n `58` status `ready` deltaP `-14.918` edge `-0.0434` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
