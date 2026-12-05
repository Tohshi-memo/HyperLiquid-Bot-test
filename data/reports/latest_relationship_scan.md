# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T16:52:26.045007+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3976`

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

- `market_context_high->unknown_4h` score `739.7633` n `58` status `ready` deltaP `2.0869` edge `61.6397` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `61.9232` n `58` status `ready` deltaP `64.9306` edge `4.7274` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.1243` n `58` status `ready` deltaP `62.6736` edge `4.0092` maxDD `0.0`
- `market_context_high->equity_24h` score `25.3141` n `58` status `ready` deltaP `34.2014` edge `1.8815` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.4554` n `58` status `ready` deltaP `50.1261` edge `1.6791` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5506` n `58` status `ready` deltaP `44.0286` edge `1.3134` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.83` n `58` status `ready` deltaP `41.6367` edge `0.5506` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.469` n `58` status `ready` deltaP `34.9769` edge `0.4171` maxDD `-1.229`
- `market_context_high->index_24h` score `5.4526` n `58` status `ready` deltaP `34.7222` edge `0.2229` maxDD `0.0`
- `market_context_high->index_4h` score `2.0022` n `58` status `ready` deltaP `21.0786` edge `0.054` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8973` n `58` status `ready` deltaP `10.0351` edge `0.3007` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5731` n `58` status `ready` deltaP `8.5381` edge `0.2445` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.2222` n `58` status `ready` deltaP `12.8995` edge `0.0921` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2986` n `58` status `ready` deltaP `9.8131` edge `0.0012` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0881` n `58` status `ready` deltaP `4.8782` edge `0.0052` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.2019` n `58` status `ready` deltaP `4.1193` edge `0.0028` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3837` n `58` status `ready` deltaP `3.3812` edge `0.0294` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4569` n `58` status `ready` deltaP `6.0976` edge `-0.0082` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.5842` n `58` status `ready` deltaP `12.6616` edge `0.0204` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7104` n `58` status `ready` deltaP `-14.918` edge `-0.0433` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
