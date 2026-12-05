# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T07:07:30.361755+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6648`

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

- `market_context_high->unknown_4h` score `623.5916` n `86` status `ready` deltaP `2.4957` edge `51.956` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `32.7168` n `86` status `ready` deltaP `34.4194` edge `2.9341` maxDD `-26.9733`
- `market_context_high->equity_24h` score `14.3489` n `86` status `ready` deltaP `23.4738` edge `1.0589` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `9.3416` n `86` status `ready` deltaP `32.9729` edge `1.1358` maxDD `-8.3047`
- `market_context_high->crypto_alt_24h` score `9.1905` n `86` status `ready` deltaP `29.0738` edge `1.9097` maxDD `-64.6874`
- `market_context_high->commodity_24h` score `6.846` n `86` status `ready` deltaP `41.6021` edge `0.3855` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.9233` n `86` status `ready` deltaP `27.9514` edge `0.1406` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.5153` n `86` status `ready` deltaP `16.4669` edge `0.7437` maxDD `-22.2235`
- `market_context_high->equity_4h` score `0.7136` n `86` status `ready` deltaP `8.1041` edge `0.1918` maxDD `-4.0142`
- `market_context_high->crypto_major_1h` score `0.6042` n `86` status `ready` deltaP `5.6886` edge `0.1881` maxDD `-9.2181`
- `market_context_high->fx_1h` score `0.4679` n `86` status `ready` deltaP `13.01` edge `0.0016` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.034` n `86` status `ready` deltaP `3.2367` edge `0.0575` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.0528` n `86` status `ready` deltaP `10.2347` edge `-0.0021` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.2358` n `86` status `ready` deltaP `3.7077` edge `0.0012` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.2432` n `86` status `ready` deltaP `-1.8521` edge `0.1383` maxDD `-8.9037`
- `market_context_high->fx_24h` score `-0.377` n `86` status `ready` deltaP `16.7676` edge `0.0365` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.3792` n `86` status `ready` deltaP `-1.7123` edge `0.0293` maxDD `-0.3197`
- `market_context_high->index_1h` score `-0.453` n `86` status `ready` deltaP `-2.1306` edge `0.0014` maxDD `-0.2889`
- `market_context_high->equity_1h` score `-0.9228` n `86` status `ready` deltaP `-4.2264` edge `-0.0051` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.7526` n `86` status `ready` deltaP `-10.0856` edge `-0.0163` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
