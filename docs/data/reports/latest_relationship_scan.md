# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T11:52:30.183705+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8324`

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

- `market_context_high->equity_24h` score `6.7113` n `80` status `ready` deltaP `18.6806` edge `0.4544` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3894` n `80` status `ready` deltaP `28.4722` edge `0.0093` maxDD `0.0`
- `market_context_high->index_24h` score `1.3917` n `80` status `ready` deltaP `16.0764` edge `0.0615` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.269` n `92` status `ready` deltaP `8.7672` edge `0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.426` n `92` status `ready` deltaP `-2.2455` edge `0.0066` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.566` n `92` status `ready` deltaP `-0.9763` edge `-0.0078` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.6227` n `80` status `ready` deltaP `3.7153` edge `-0.016` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6596` n `92` status `ready` deltaP `-4.12` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7793` n `92` status `ready` deltaP `-3.4332` edge `-0.0034` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0038` n `92` status `ready` deltaP `-1.299` edge `-0.0082` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1442` n `80` status `ready` deltaP `1.4931` edge `-0.0519` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.5675` n `92` status `ready` deltaP `-3.7182` edge `0.0275` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5677` n `92` status `ready` deltaP `-15.3698` edge `0.036` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8794` n `92` status `ready` deltaP `-10.0278` edge `0.0007` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1072` n `92` status `ready` deltaP `-4.3413` edge `-0.0536` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.315` n `92` status `ready` deltaP `-8.546` edge `-0.041` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5547` n `92` status `ready` deltaP `3.2542` edge `0.1279` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5699` n `92` status `ready` deltaP `-13.1997` edge `-0.1198` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.9175` n `92` status `ready` deltaP `-13.2954` edge `-0.2553` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.2944` n `80` status `ready` deltaP `-18.7153` edge `-0.0495` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
