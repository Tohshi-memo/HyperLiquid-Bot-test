# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T15:07:28.623768+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8316`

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

- `market_context_high->equity_24h` score `6.2849` n `80` status `ready` deltaP `17.9861` edge `0.4235` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.1713` n `80` status `ready` deltaP `26.7361` edge `0.0027` maxDD `0.0`
- `market_context_high->index_24h` score `1.3134` n `80` status `ready` deltaP `15.3819` edge `0.0596` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2418` n `92` status `ready` deltaP `8.3181` edge `-0.0004` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4688` n `92` status `ready` deltaP `-2.5449` edge `0.0031` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5013` n `92` status `ready` deltaP `-0.5272` edge `-0.0025` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.5024` n `80` status `ready` deltaP `5.2778` edge `-0.011` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.5841` n `92` status `ready` deltaP `-3.2218` edge `-0.0022` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6354` n `92` status `ready` deltaP `-2.0612` edge `0.0059` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-0.9871` n `92` status `ready` deltaP `-2.6511` edge `0.0948` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.0302` n `92` status `ready` deltaP `-1.299` edge `-0.0104` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1609` n `80` status `ready` deltaP `1.6667` edge `-0.0552` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6223` n `92` status `ready` deltaP `-15.3698` edge `0.029` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.6718` n `92` status `ready` deltaP `-3.5928` edge `-0.0223` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.7615` n `92` status `ready` deltaP `-8.9607` edge `0.0087` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0577` n `92` status `ready` deltaP `-8.0969` edge `-0.011` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.2761` n `92` status `ready` deltaP `4.3213` edge `0.1565` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2676` n `92` status `ready` deltaP `-12.9003` edge `-0.0966` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6655` n `92` status `ready` deltaP `-12.3807` edge `-0.2291` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.8981` n `80` status `ready` deltaP `-19.9306` edge `-0.1188` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
