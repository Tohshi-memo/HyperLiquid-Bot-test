# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T00:37:28.390496+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6320`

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

- `market_context_high->unknown_4h` score `314.5718` n `112` status `ready` deltaP `1.8728` edge `26.2085` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `8.1214` n `112` status `ready` deltaP `17.6835` edge `1.8655` maxDD `-58.7083`
- `market_context_high->equity_24h` score `7.7745` n `112` status `ready` deltaP `17.1627` edge `0.5531` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.538` n `112` status `ready` deltaP `40.3274` edge `0.285` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `3.2717` n `112` status `ready` deltaP `18.1838` edge `0.7708` maxDD `-24.8061`
- `market_context_high->index_24h` score `1.9701` n `112` status `ready` deltaP `17.6835` edge `0.0814` maxDD `-0.1424`
- `market_context_high->fx_1h` score `0.5651` n `112` status `ready` deltaP `11.0297` edge `0.0019` maxDD `-0.2674`
- `market_context_high->commodity_1h` score `-0.2256` n `112` status `ready` deltaP `3.7372` edge `0.0023` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.2308` n `112` status `ready` deltaP `6.0758` edge `0.0009` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2477` n `112` status `ready` deltaP `15.4265` edge `0.0451` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-0.3333` n `112` status `ready` deltaP `1.5291` edge `0.1459` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5906` n `112` status `ready` deltaP `-3.7372` edge `0.0004` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.7574` n `112` status `ready` deltaP `-0.7839` edge `0.0427` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.778` n `112` status `ready` deltaP `-0.7186` edge `0.1082` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8464` n `112` status `ready` deltaP `-1.8178` edge `-0.0036` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9084` n `112` status `ready` deltaP `-6.111` edge `-0.013` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.5206` n `112` status `ready` deltaP `-2.9352` edge `0.0801` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.8084` n `112` status `ready` deltaP `-10.8667` edge `0.0154` maxDD `-0.984`
- `market_context_high->crypto_alt_4h` score `-2.5676` n `112` status `ready` deltaP `6.7726` edge `0.39` maxDD `-49.8133`
- `market_context_high->metal_4h` score `-2.8321` n `112` status `ready` deltaP `-15.7665` edge `-0.0377` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
