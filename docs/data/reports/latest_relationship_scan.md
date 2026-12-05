# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T01:07:38.204651+00:00`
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

- `market_context_high->unknown_4h` score `328.0392` n `110` status `ready` deltaP `1.8403` edge `27.331` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `9.1709` n `110` status `ready` deltaP `18.69` edge `1.9482` maxDD `-55.7633`
- `market_context_high->equity_24h` score `8.3606` n `110` status `ready` deltaP `17.3801` edge `0.6005` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.621` n `110` status `ready` deltaP `40.4798` edge `0.2909` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `3.7142` n `110` status `ready` deltaP `19.174` edge `0.8061` maxDD `-24.2869`
- `market_context_high->index_24h` score `2.2769` n `110` status `ready` deltaP `19.3719` edge `0.0871` maxDD `-0.1202`
- `market_context_high->fx_1h` score `0.3671` n `110` status `ready` deltaP `11.0261` edge `0.0019` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.2173` n `110` status `ready` deltaP `16.0858` edge `0.0446` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.2236` n `110` status `ready` deltaP `6.2445` edge `0.0007` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2588` n `110` status `ready` deltaP `3.1437` edge `0.002` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.3989` n `110` status `ready` deltaP `0.822` edge `0.1422` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.6239` n `110` status `ready` deltaP `-4.3631` edge `0.0003` maxDD `-0.4295`
- `market_context_high->equity_4h` score `-0.7616` n `110` status `ready` deltaP `-1.2416` edge `0.1138` maxDD `-6.9193`
- `market_context_high->commodity_4h` score `-0.7998` n `110` status `ready` deltaP `-1.5993` edge `0.0427` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.8864` n `110` status `ready` deltaP `-2.3625` edge `-0.0051` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.963` n `110` status `ready` deltaP `-7.1012` edge `-0.0134` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.5725` n `110` status `ready` deltaP `-3.7235` edge `0.0787` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.837` n `110` status `ready` deltaP `-11.5521` edge `0.0163` maxDD `-0.984`
- `market_context_high->crypto_alt_4h` score `-1.9467` n `110` status `ready` deltaP `7.633` edge `0.4362` maxDD `-47.6`
- `market_context_high->metal_4h` score `-2.8983` n `110` status `ready` deltaP `-16.5493` edge `-0.038` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
