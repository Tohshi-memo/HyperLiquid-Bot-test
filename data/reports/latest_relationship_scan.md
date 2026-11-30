# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T03:37:39.411772+00:00`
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

- `market_context_high->commodity_24h` score `3.4369` n `65` status `ready` deltaP `34.2014` edge `0.0584` maxDD `0.0`
- `market_context_high->equity_24h` score `1.506` n `65` status `ready` deltaP `15.2191` edge `0.0437` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1521` n `65` status `ready` deltaP `15.8307` edge `0.0122` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3408` n `65` status `ready` deltaP `12.6149` edge `-0.003` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2683` n `92` status `ready` deltaP `8.7672` edge `0.0` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.0924` n `83` status `ready` deltaP `3.6512` edge `0.0043` maxDD `-0.2391`
- `market_context_high->commodity_1h` score `-0.3372` n `92` status `ready` deltaP `-1.0479` edge `0.01` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6075` n `92` status `ready` deltaP `-3.2218` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6415` n `92` status `ready` deltaP `-2.1739` edge `-0.0095` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9307` n `65` status `ready` deltaP `3.6779` edge `-0.0391` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2492` n `83` status `ready` deltaP `-3.0267` edge `-0.0103` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.8849` n `83` status `ready` deltaP `-19.8502` edge `0.0252` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.1012` n `92` status `ready` deltaP `-4.3413` edge `-0.0531` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.283` n `83` status `ready` deltaP `-16.0043` edge `-0.0112` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.4093` n `92` status `ready` deltaP `-9.4442` edge `-0.0471` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-2.6621` n `83` status `ready` deltaP `-9.7983` edge `-0.0723` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.0363` n `83` status `ready` deltaP `-4.4336` edge `-0.0108` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6958` n `92` status `ready` deltaP `-14.0979` edge `-0.1243` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-10.2113` n `83` status `ready` deltaP `-21.4829` edge `-0.3666` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.4064` n `65` status `ready` deltaP `-30.6463` edge `-0.4789` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
