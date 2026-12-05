# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T18:07:24.514381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3895`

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

- `market_context_high->unknown_4h` score `857.7758` n `55` status `ready` deltaP `1.9928` edge `71.4747` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `190.2903` n `55` status `ready` deltaP `3.6989` edge `15.8415` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `63.4807` n `55` status `ready` deltaP `65.7986` edge `4.8514` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.9625` n `55` status `ready` deltaP `63.5417` edge `4.1566` maxDD `0.0`
- `market_context_high->equity_24h` score `26.0712` n `55` status `ready` deltaP `35.0694` edge `1.9388` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.9712` n `55` status `ready` deltaP `50.8287` edge `1.7174` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1032` n `55` status `ready` deltaP `46.3969` edge `1.3416` maxDD `-3.385`
- `market_context_high->commodity_24h` score `9.0791` n `55` status `ready` deltaP `41.3762` edge `0.5731` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.5418` n `55` status `ready` deltaP `34.5067` edge `0.4263` maxDD `-1.229`
- `market_context_high->index_24h` score `5.5892` n `55` status `ready` deltaP `35.5903` edge `0.2285` maxDD `0.0`
- `market_context_high->index_4h` score `1.9299` n `55` status `ready` deltaP `19.9501` edge `0.0555` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.6508` n `55` status `ready` deltaP `8.865` edge `0.2769` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.3352` n `55` status `ready` deltaP `7.368` edge `0.2218` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.9533` n `55` status `ready` deltaP `10.5128` edge `0.0856` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2792` n `55` status `ready` deltaP `9.4856` edge `0.0009` maxDD `-0.2674`
- `market_context_high->commodity_1h` score `-0.2863` n `55` status `ready` deltaP `3.0049` edge `-0.0006` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.301` n `55` status `ready` deltaP `2.3217` edge `0.0045` maxDD `-0.2714`
- `market_context_high->fx_4h` score `-0.4469` n `55` status `ready` deltaP `6.3969` edge `-0.0094` maxDD `-1.3055`
- `market_context_high->fx_24h` score `-0.704` n `55` status `ready` deltaP `10.8965` edge `0.0168` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7046` n `55` status `ready` deltaP `0.8247` edge `0.0197` maxDD `-3.0464`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
