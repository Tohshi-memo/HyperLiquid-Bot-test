# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T12:22:31.798244+00:00`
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

- `market_context_high->unknown_4h` score `619.9845` n `65` status `ready` deltaP `2.2725` edge `51.6569` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `52.8015` n `65` status `ready` deltaP `57.711` edge `4.0528` maxDD `-1.9929`
- `market_context_high->crypto_alt_24h` score `41.7786` n `65` status `ready` deltaP `50.8627` edge `3.2702` maxDD `-7.8857`
- `market_context_high->equity_24h` score `21.9537` n `65` status `ready` deltaP `31.0764` edge `1.6223` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `20.7673` n `65` status `ready` deltaP `47.7392` edge `1.471` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `13.7684` n `65` status `ready` deltaP `34.5591` edge `1.0696` maxDD `-9.2104`
- `market_context_high->commodity_24h` score `8.0874` n `65` status `ready` deltaP `40.7399` edge `0.4947` maxDD `-3.3879`
- `market_context_high->equity_4h` score `5.9318` n `65` status `ready` deltaP `27.9221` edge `0.3402` maxDD `-1.229`
- `market_context_high->index_24h` score `4.899` n `65` status `ready` deltaP `31.5972` edge `0.1976` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.4564` n `65` status `ready` deltaP `9.6845` edge `0.2645` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.3703` n `65` status `ready` deltaP `14.395` edge `0.0459` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.0676` n `65` status `ready` deltaP `6.1584` edge `0.2038` maxDD `-6.3055`
- `market_context_high->commodity_4h` score `0.483` n `65` status `ready` deltaP `5.924` edge `0.077` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.4533` n `65` status `ready` deltaP `12.6531` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0098` n `65` status `ready` deltaP `11.1773` edge `-0.0048` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.09` n `65` status `ready` deltaP `6.2414` edge `0.003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.2514` n `65` status `ready` deltaP `3.0309` edge `0.0039` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.7294` n `65` status `ready` deltaP `1.2345` edge `0.0149` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.7446` n `65` status `ready` deltaP `13.7179` edge `0.0262` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.8912` n `65` status `ready` deltaP `-18.2598` edge `-0.0442` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
