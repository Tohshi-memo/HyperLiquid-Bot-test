# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T03:22:33.451045+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8949`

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

- `market_context_high->commodity_24h` score `3.4784` n `65` status `ready` deltaP `34.375` edge `0.0607` maxDD `0.0`
- `market_context_high->equity_24h` score `1.4508` n `65` status `ready` deltaP `15.2191` edge `0.0391` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1557` n `65` status `ready` deltaP `15.8307` edge `0.0125` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3336` n `65` status `ready` deltaP `12.6149` edge `-0.0036` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2597` n `92` status `ready` deltaP `8.6175` edge `-0.0001` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.0578` n `82` status `ready` deltaP `4.1158` edge `0.0049` maxDD `-0.1802`
- `market_context_high->commodity_1h` score `-0.3356` n `92` status `ready` deltaP `-1.0479` edge `0.0102` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.5989` n `92` status `ready` deltaP `-3.0721` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6322` n `92` status `ready` deltaP `-2.0242` edge `-0.0093` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9299` n `65` status `ready` deltaP `3.6779` edge `-0.039` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2107` n `82` status `ready` deltaP `-2.5915` edge `-0.01` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.9431` n `82` status `ready` deltaP `-20.5792` edge `0.0226` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.0916` n `92` status `ready` deltaP `-4.3413` edge `-0.0523` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.3218` n `82` status `ready` deltaP `-16.6158` edge `-0.0121` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3961` n `92` status `ready` deltaP `-9.2945` edge `-0.0464` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-2.7534` n `82` status `ready` deltaP `-10.5183` edge `-0.0792` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.1742` n `82` status `ready` deltaP `-5.0305` edge `-0.0245` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6946` n `92` status `ready` deltaP `-14.0979` edge `-0.1242` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-10.3679` n `82` status `ready` deltaP `-22.4086` edge `-0.3805` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.3217` n `65` status `ready` deltaP `-30.4727` edge `-0.473` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
