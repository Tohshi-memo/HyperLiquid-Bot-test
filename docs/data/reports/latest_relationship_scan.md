# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T12:37:26.279366+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8320`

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

- `market_context_high->equity_24h` score `6.6945` n `80` status `ready` deltaP `18.6806` edge `0.453` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.334` n `80` status `ready` deltaP `28.125` edge `0.007` maxDD `0.0`
- `market_context_high->index_24h` score `1.3929` n `80` status `ready` deltaP `16.0764` edge `0.0616` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2519` n `92` status `ready` deltaP `8.4678` edge `-0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.426` n `92` status `ready` deltaP `-2.2455` edge `0.0066` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5566` n `92` status `ready` deltaP `-0.8266` edge `-0.0076` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.6188` n `80` status `ready` deltaP `3.7153` edge `-0.0155` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6519` n `92` status `ready` deltaP `-3.9703` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7336` n `92` status `ready` deltaP `-2.9758` edge `-0.0006` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0134` n `92` status `ready` deltaP `-1.299` edge `-0.009` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.152` n `80` status `ready` deltaP `1.4931` edge `-0.0529` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3518` n `92` status `ready` deltaP `-3.2609` edge `0.0521` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5911` n `92` status `ready` deltaP `-15.3698` edge `0.033` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8346` n `92` status `ready` deltaP `-9.5705` edge `0.0034` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0809` n `92` status `ready` deltaP `-4.1916` edge `-0.0524` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2893` n `92` status `ready` deltaP `-8.3963` edge `-0.0387` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.3936` n `92` status `ready` deltaP `3.7115` edge `0.1455` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5699` n `92` status `ready` deltaP `-13.1997` edge `-0.1198` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.7962` n `92` status `ready` deltaP `-12.8381` edge `-0.2428` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.4291` n `80` status `ready` deltaP `-19.2361` edge `-0.0633` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
