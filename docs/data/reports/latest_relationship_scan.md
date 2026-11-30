# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T09:37:25.028939+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8724`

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

- `market_context_high->equity_24h` score `5.5537` n `75` status `ready` deltaP `17.6806` edge `0.3646` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5684` n `75` status `ready` deltaP `30.0347` edge `0.0138` maxDD `0.0`
- `market_context_high->index_24h` score `1.1293` n `75` status `ready` deltaP `15.0764` edge `0.0463` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2846` n `92` status `ready` deltaP `9.0666` edge `0.0001` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.1632` n `75` status `ready` deltaP `7.2153` edge `-0.0091` maxDD `-1.127`
- `market_context_high->commodity_1h` score `-0.4112` n `92` status `ready` deltaP `-2.0958` edge `0.0075` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5722` n `92` status `ready` deltaP `-1.126` edge `-0.0076` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6495` n `92` status `ready` deltaP `-3.9703` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8909` n `92` status `ready` deltaP `-4.5002` edge `-0.0106` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9468` n `92` status `ready` deltaP `-0.8417` edge `-0.0065` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.0293` n `75` status `ready` deltaP `2.9514` edge `-0.0469` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5231` n `92` status `ready` deltaP `-15.2174` edge `0.0407` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9699` n `92` status `ready` deltaP `-10.9424` edge `-0.0048` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0173` n `92` status `ready` deltaP `-3.7425` edge `-0.0501` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0184` n `92` status `ready` deltaP `-4.7853` edge `-0.0232` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.3228` n `92` status `ready` deltaP `-8.6957` edge `-0.041` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0182` n `92` status `ready` deltaP `2.0347` edge `0.0766` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5675` n `92` status `ready` deltaP `-13.3494` edge `-0.1186` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2024` n `92` status `ready` deltaP `-13.6003` edge `-0.2898` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.5922` n `75` status `ready` deltaP `-21.6528` edge `-0.1963` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
