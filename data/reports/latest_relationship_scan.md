# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T03:07:26.941130+00:00`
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

- `market_context_high->commodity_24h` score `3.5163` n `65` status `ready` deltaP `34.5486` edge `0.0627` maxDD `0.0`
- `market_context_high->equity_24h` score `1.3848` n `65` status `ready` deltaP `15.2191` edge `0.0336` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1605` n `65` status `ready` deltaP `15.8307` edge `0.0129` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.324` n `65` status `ready` deltaP `12.6149` edge `-0.0044` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2511` n `92` status `ready` deltaP `8.4678` edge `-0.0002` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.039` n `81` status `ready` deltaP `4.5958` edge `0.0057` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3356` n `92` status `ready` deltaP `-1.0479` edge `0.0102` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.5981` n `92` status `ready` deltaP `-3.0721` edge `-0.005` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6322` n `92` status `ready` deltaP `-2.0242` edge `-0.0093` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9315` n `65` status `ready` deltaP `3.6779` edge `-0.0392` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.176` n `81` status `ready` deltaP `-2.1417` edge `-0.0101` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.9946` n `81` status `ready` deltaP `-21.3302` edge `0.021` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.0916` n `92` status `ready` deltaP `-4.3413` edge `-0.0523` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.3758` n `81` status `ready` deltaP `-17.3987` edge `-0.0138` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3922` n `92` status `ready` deltaP `-9.2945` edge `-0.0459` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-2.8986` n `81` status `ready` deltaP `-11.256` edge `-0.0929` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.4481` n `81` status `ready` deltaP `-5.7984` edge `-0.0545` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6922` n `92` status `ready` deltaP `-14.0979` edge `-0.124` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.3577` n `81` status `ready` deltaP `-23.3571` edge `-0.4081` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.2502` n `65` status `ready` deltaP `-30.2991` edge `-0.4682` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
