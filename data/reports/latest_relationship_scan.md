# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T12:37:23.590525+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3933`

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

- `market_context_high->unknown_4h` score `641.573` n `64` status `ready` deltaP `2.2485` edge `53.4561` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `53.9216` n `64` status `ready` deltaP `59.2014` edge `4.121` maxDD `-1.1098`
- `market_context_high->crypto_alt_24h` score `43.2482` n `64` status `ready` deltaP `52.2569` edge `3.3512` maxDD `-5.6451`
- `market_context_high->equity_24h` score `22.3588` n `64` status `ready` deltaP `31.25` edge `1.6549` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.2002` n `64` status `ready` deltaP `49.0854` edge `1.4981` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `14.4734` n `64` status `ready` deltaP `35.7851` edge `1.1021` maxDD `-8.0975`
- `market_context_high->commodity_24h` score `8.1538` n `64` status `ready` deltaP `40.625` edge `0.501` maxDD `-3.3879`
- `market_context_high->equity_4h` score `6.2275` n `64` status `ready` deltaP `29.2683` edge `0.3517` maxDD `-1.229`
- `market_context_high->index_24h` score `4.9501` n `64` status `ready` deltaP `31.7708` edge `0.2007` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.6569` n `64` status `ready` deltaP `10.5258` edge `0.2756` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.4758` n `64` status `ready` deltaP `15.5488` edge `0.047` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.2413` n `64` status `ready` deltaP `6.9517` edge `0.2151` maxDD `-5.8505`
- `market_context_high->commodity_4h` score `0.5582` n `64` status `ready` deltaP `6.6692` edge `0.0783` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.5031` n `64` status `ready` deltaP `13.5666` edge `0.0024` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0569` n `64` status `ready` deltaP `10.6326` edge `-0.0051` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1212` n `64` status `ready` deltaP `5.6699` edge `0.0028` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.1767` n `64` status `ready` deltaP `3.9203` edge `0.0042` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.609` n `64` status `ready` deltaP `2.1239` edge `0.019` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6814` n `64` status `ready` deltaP `14.5833` edge `0.0257` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.8581` n `64` status `ready` deltaP `-17.6829` edge `-0.0438` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
