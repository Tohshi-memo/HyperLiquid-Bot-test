# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T04:07:27.935442+00:00`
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

- `market_context_high->commodity_24h` score `3.3539` n `65` status `ready` deltaP `33.8542` edge `0.0538` maxDD `0.0`
- `market_context_high->equity_24h` score `1.6236` n `65` status `ready` deltaP `15.2191` edge `0.0535` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1449` n `65` status `ready` deltaP `15.8307` edge `0.0116` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3552` n `65` status `ready` deltaP `12.6149` edge `-0.0018` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2768` n `92` status `ready` deltaP `8.9169` edge `0.0001` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.274` n `85` status `ready` deltaP `2.613` edge `0.0025` maxDD `-0.42`
- `market_context_high->commodity_1h` score `-0.3395` n `92` status `ready` deltaP `-1.0479` edge `0.0097` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6254` n `92` status `ready` deltaP `-3.5212` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6501` n `92` status `ready` deltaP `-2.3236` edge `-0.0096` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9323` n `65` status `ready` deltaP `3.6779` edge `-0.0393` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.3191` n `85` status `ready` deltaP `-3.8558` edge `-0.0106` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.7702` n `85` status `ready` deltaP `-18.4541` edge `0.0306` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.136` n `92` status `ready` deltaP `-4.491` edge `-0.055` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.2058` n `85` status `ready` deltaP `-14.835` edge `-0.0091` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.4304` n `92` status `ready` deltaP `-9.5939` edge `-0.0488` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-2.4807` n `85` status `ready` deltaP `-8.4093` edge `-0.0583` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-3.8162` n `85` status `ready` deltaP `-3.1402` edge `0.0088` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6814` n `92` status `ready` deltaP `-13.9482` edge `-0.1241` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.9789` n `85` status `ready` deltaP `-19.6969` edge `-0.3487` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.553` n `65` status `ready` deltaP `-30.9936` edge `-0.4888` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
