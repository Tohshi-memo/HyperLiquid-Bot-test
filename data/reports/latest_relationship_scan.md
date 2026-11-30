# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T03:52:27.369639+00:00`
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

- `market_context_high->commodity_24h` score `3.3954` n `65` status `ready` deltaP `34.0278` edge `0.0561` maxDD `0.0`
- `market_context_high->equity_24h` score `1.5624` n `65` status `ready` deltaP `15.2191` edge `0.0484` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1497` n `65` status `ready` deltaP `15.8307` edge `0.012` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3468` n `65` status `ready` deltaP `12.6149` edge `-0.0025` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2768` n `92` status `ready` deltaP `8.9169` edge `0.0001` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.2005` n `84` status `ready` deltaP `3.2012` edge `0.0035` maxDD `-0.3243`
- `market_context_high->commodity_1h` score `-0.3387` n `92` status `ready` deltaP `-1.0479` edge `0.0098` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6168` n `92` status `ready` deltaP `-3.3715` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6501` n `92` status `ready` deltaP `-2.3236` edge `-0.0096` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9315` n `65` status `ready` deltaP `3.6779` edge `-0.0392` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2841` n `84` status `ready` deltaP `-3.4481` edge `-0.0104` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.8246` n `84` status `ready` deltaP `-19.142` edge `0.0282` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.13` n `92` status `ready` deltaP `-4.491` edge `-0.0545` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.2444` n `84` status `ready` deltaP `-15.4109` edge `-0.0102` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.428` n `92` status `ready` deltaP `-9.5939` edge `-0.0485` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-2.571` n `84` status `ready` deltaP `-9.0955` edge `-0.0653` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-3.9173` n `84` status `ready` deltaP `-3.8545` edge `0.0006` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6982` n `92` status `ready` deltaP `-14.0979` edge `-0.1245` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-10.0934` n `84` status `ready` deltaP `-20.5793` edge `-0.3575` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.4863` n `65` status `ready` deltaP `-30.82` edge `-0.4844` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
