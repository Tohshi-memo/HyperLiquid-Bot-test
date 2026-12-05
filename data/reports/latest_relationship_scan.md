# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T07:52:27.630485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6626`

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

- `market_context_high->unknown_4h` score `680.749` n `83` status `ready` deltaP `2.4537` edge `56.7194` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `34.6406` n `83` status `ready` deltaP `37.0252` edge `3.0461` maxDD `-25.4973`
- `market_context_high->equity_24h` score `15.0084` n `83` status `ready` deltaP `23.8265` edge `1.1115` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `11.2039` n `83` status `ready` deltaP `31.5114` edge `2.0543` maxDD `-57.9054`
- `market_context_high->crypto_major_4h` score `10.0315` n `83` status `ready` deltaP `35.0794` edge `1.1744` maxDD `-6.4407`
- `market_context_high->commodity_24h` score `7.0129` n `83` status `ready` deltaP `41.6186` edge `0.3993` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.069` n `83` status `ready` deltaP `18.1531` edge `0.7704` maxDD `-20.5801`
- `market_context_high->index_24h` score `4.0322` n `83` status `ready` deltaP `28.4722` edge `0.1462` maxDD `0.0`
- `market_context_high->equity_4h` score `1.0791` n `83` status `ready` deltaP `10.0004` edge `0.2072` maxDD `-3.5082`
- `market_context_high->crypto_major_1h` score `0.7493` n `83` status `ready` deltaP `6.1413` edge `0.1958` maxDD `-8.5873`
- `market_context_high->fx_1h` score `0.417` n `83` status `ready` deltaP `12.0301` edge `0.0016` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.1724` n `83` status `ready` deltaP `4.4868` edge `0.0607` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-0.1027` n `83` status `ready` deltaP `-0.6385` edge `0.1451` maxDD `-8.6537`
- `market_context_high->fx_4h` score `-0.1499` n `83` status `ready` deltaP `9.0949` edge `-0.0026` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.1622` n `83` status `ready` deltaP `5.1078` edge `0.0013` maxDD `-1.1581`
- `market_context_high->index_4h` score `-0.2333` n `83` status `ready` deltaP `0.3471` edge `0.0314` maxDD `-0.2522`
- `market_context_high->index_1h` score `-0.3676` n `83` status `ready` deltaP `-0.5808` edge `0.0018` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.4813` n `83` status `ready` deltaP `15.6438` edge `0.0353` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.8085` n `83` status `ready` deltaP `-2.6766` edge `-0.0019` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.6328` n `83` status `ready` deltaP `-8.5726` edge `-0.0164` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
