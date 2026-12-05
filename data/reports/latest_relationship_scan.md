# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T07:37:29.880590+00:00`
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

- `market_context_high->unknown_4h` score `661.327` n `84` status `ready` deltaP `2.468` edge `55.1008` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `33.9408` n `84` status `ready` deltaP `36.1359` edge `3.0065` maxDD `-26.1874`
- `market_context_high->equity_24h` score `14.7735` n `84` status `ready` deltaP `23.7103` edge `1.0927` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `10.5305` n `84` status `ready` deltaP `30.6795` edge `2.0058` maxDD `-60.1551`
- `market_context_high->crypto_major_4h` score `9.7849` n `84` status `ready` deltaP `34.3568` edge `1.1603` maxDD `-7.1229`
- `market_context_high->commodity_24h` score `6.9564` n `84` status `ready` deltaP `41.6171` edge `0.3946` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.9943` n `84` status `ready` deltaP `28.2986` edge `0.1442` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.8838` n `84` status `ready` deltaP `17.5741` edge `0.7612` maxDD `-21.1015`
- `market_context_high->equity_4h` score `0.9485` n `84` status `ready` deltaP `9.3496` edge `0.2015` maxDD `-3.7113`
- `market_context_high->crypto_major_1h` score `0.6396` n `84` status `ready` deltaP `5.5389` edge `0.1906` maxDD `-8.9753`
- `market_context_high->fx_1h` score `0.4345` n `84` status `ready` deltaP `12.3681` edge `0.0016` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.1289` n `84` status `ready` deltaP `4.1086` edge `0.0596` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.1173` n `84` status `ready` deltaP `9.4875` edge `-0.0025` maxDD `-1.3089`
- `market_context_high->crypto_alt_1h` score `-0.1451` n `84` status `ready` deltaP `-1.1549` edge `0.1431` maxDD `-8.6537`
- `market_context_high->commodity_1h` score `-0.1872` n `84` status `ready` deltaP `4.6265` edge `0.0013` maxDD `-1.1581`
- `market_context_high->index_4h` score `-0.3519` n `84` status `ready` deltaP `-0.3557` edge `0.0307` maxDD `-0.2789`
- `market_context_high->index_1h` score `-0.3949` n `84` status `ready` deltaP `-1.0621` edge `0.0016` maxDD `-0.2788`
- `market_context_high->fx_24h` score `-0.4503` n `84` status `ready` deltaP `15.9722` edge `0.0357` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.8554` n `84` status `ready` deltaP `-3.3076` edge `-0.0037` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.6741` n `84` status `ready` deltaP `-9.089` edge `-0.0164` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
