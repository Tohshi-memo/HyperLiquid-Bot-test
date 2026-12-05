# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T08:07:26.228157+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6848`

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

- `market_context_high->unknown_4h` score `656.7061` n `82` status `ready` deltaP `2.5915` edge `54.7149` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `35.3463` n `82` status `ready` deltaP `37.9362` edge `3.0861` maxDD `-24.8122`
- `market_context_high->equity_24h` score `15.2468` n `82` status `ready` deltaP `23.9414` edge `1.1306` maxDD `-0.2384`
- `market_context_high->crypto_alt_24h` score `11.8834` n `82` status `ready` deltaP `32.3636` edge `2.1038` maxDD `-55.6832`
- `market_context_high->crypto_major_4h` score `10.239` n `82` status `ready` deltaP `35.8231` edge `1.1866` maxDD `-6.018`
- `market_context_high->commodity_24h` score `7.0703` n `82` status `ready` deltaP `41.6159` edge `0.4041` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `4.2371` n `82` status `ready` deltaP `18.75` edge `0.7788` maxDD `-20.18`
- `market_context_high->index_24h` score `4.0701` n `82` status `ready` deltaP `28.6458` edge `0.1482` maxDD `0.0`
- `market_context_high->equity_4h` score `1.8466` n `82` status `ready` deltaP `10.6707` edge `0.2123` maxDD `-3.3645`
- `market_context_high->crypto_major_1h` score `0.835` n `82` status `ready` deltaP `6.7584` edge `0.1997` maxDD `-8.3496`
- `market_context_high->fx_1h` score `0.398` n `82` status `ready` deltaP `11.6803` edge `0.0015` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.2157` n `82` status `ready` deltaP `4.8781` edge `0.0617` maxDD `-1.0997`
- `market_context_high->index_4h` score `-0.1122` n `82` status `ready` deltaP `1.0671` edge `0.0322` maxDD `-0.2265`
- `market_context_high->commodity_1h` score `-0.1262` n `82` status `ready` deltaP `5.7543` edge `0.0016` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.1479` n `82` status `ready` deltaP `-1.3291` edge `0.1439` maxDD `-8.6537`
- `market_context_high->fx_4h` score `-0.1848` n `82` status `ready` deltaP `8.689` edge `-0.0028` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.341` n `82` status `ready` deltaP `-0.084` edge `0.0019` maxDD `-0.2714`
- `market_context_high->fx_24h` score `-0.5146` n `82` status `ready` deltaP `15.3032` edge `0.0348` maxDD `-5.0429`
- `market_context_high->equity_1h` score `-0.7655` n `82` status `ready` deltaP `-2.0301` edge `-0.0007` maxDD `-3.0464`
- `market_context_high->metal_1h` score `-1.6785` n `82` status `ready` deltaP `-9.1135` edge `-0.0166` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
