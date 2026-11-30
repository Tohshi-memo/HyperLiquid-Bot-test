# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T18:37:44.114454+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8464`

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

- `market_context_high->equity_24h` score `4.1645` n `80` status `ready` deltaP `15.5556` edge `0.263` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4439` n `80` status `ready` deltaP `28.2986` edge `0.015` maxDD `0.0`
- `market_context_high->index_24h` score `0.9521` n `80` status `ready` deltaP `12.9514` edge `0.0457` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2575` n `93` status `ready` deltaP `8.6359` edge `-0.0005` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2809` n `80` status `ready` deltaP `7.7083` edge `0.0012` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4695` n `93` status `ready` deltaP `-2.6334` edge `0.0036` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5539` n `93` status `ready` deltaP `-1.3135` edge `-0.004` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6226` n `93` status `ready` deltaP `-3.8584` edge `-0.0029` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.674` n `92` status `ready` deltaP `-2.5185` edge `0.004` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0134` n `92` status `ready` deltaP `-1.299` edge `-0.009` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.3184` n `80` status `ready` deltaP `1.6667` edge `-0.0754` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3684` n `92` status `ready` deltaP `-4.4804` edge `0.0581` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6193` n `92` status `ready` deltaP `-15.5223` edge `0.0304` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8413` n `92` status `ready` deltaP `-10.1802` edge `0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.9414` n `93` status `ready` deltaP `-5.1783` edge `-0.0342` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3209` n `93` status `ready` deltaP `-9.8883` edge `-0.0328` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.543` n `92` status `ready` deltaP `4.1689` edge `0.1233` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5402` n `93` status `ready` deltaP `-14.4485` edge `-0.109` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-6.2741` n `92` status `ready` deltaP `1.7895` edge `-0.5281` maxDD `-0.2001`
- `market_context_high->crypto_alt_4h` score `-8.9576` n `92` status `ready` deltaP `-12.8381` edge `-0.2635` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
