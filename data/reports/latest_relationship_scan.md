# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T13:37:24.503207+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10456`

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

- `market_context_high->unknown_24h` score `769.4591` n `37` status `ready` deltaP `2.0833` edge `64.1077` maxDD `0.0`
- `market_context_high->unknown_4h` score `202.1706` n `57` status `ready` deltaP `4.3432` edge `16.8291` maxDD `-0.5073`
- `market_context_high->equity_24h` score `25.1724` n `37` status `ready` deltaP `36.2847` edge `1.8558` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.196` n `37` status `ready` deltaP `37.7487` edge `1.2717` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.2377` n `37` status `ready` deltaP `18.187` edge `0.8952` maxDD `-16.7312`
- `market_context_high->index_24h` score `3.035` n `37` status `ready` deltaP `24.0381` edge `0.1314` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.978` n `37` status `ready` deltaP `15.9582` edge `0.1888` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7877` n `57` status `ready` deltaP `11.7832` edge `0.2402` maxDD `-3.5821`
- `market_context_high->unknown_1h` score `2.3819` n `57` status `ready` deltaP `2.6474` edge `0.1879` maxDD `-0.231`
- `market_context_high->fx_24h` score `2.0865` n `37` status `ready` deltaP `26.5438` edge `0.0341` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `2.0083` n `57` status `ready` deltaP `7.5124` edge `0.4729` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6942` n `57` status `ready` deltaP `16.2094` edge `0.0579` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6304` n `57` status `ready` deltaP `22.1598` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4376` n `57` status `ready` deltaP `12.4934` edge `0.0791` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6193` n `57` status `ready` deltaP `3.8949` edge `0.1213` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.5111` n `57` status `ready` deltaP `14.9727` edge `0.0025` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.0203` n `57` status `ready` deltaP `6.0327` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3899` n `57` status `ready` deltaP `1.4843` edge `0.0102` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8449` n `57` status `ready` deltaP `-8.1941` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.9377` n `57` status `ready` deltaP `-2.0994` edge `0.0174` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
