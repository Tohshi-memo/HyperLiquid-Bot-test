# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T13:37:30.084318+00:00`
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

- `market_context_high->equity_24h` score `6.7017` n `80` status `ready` deltaP `18.6806` edge `0.4536` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.24` n `80` status `ready` deltaP `27.4306` edge `0.0038` maxDD `0.0`
- `market_context_high->index_24h` score `1.3989` n `80` status `ready` deltaP `16.0764` edge `0.0621` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4478` n `92` status `ready` deltaP `-2.5449` edge `0.0058` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5418` n `92` status `ready` deltaP `-0.8266` edge `-0.0057` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.5831` n `80` status `ready` deltaP `4.2361` edge `-0.0144` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.623` n `92` status `ready` deltaP `-3.6709` edge `-0.0042` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6723` n `92` status `ready` deltaP `-2.3661` edge `0.0032` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0242` n `92` status `ready` deltaP `-1.299` edge `-0.0099` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.083` n `92` status `ready` deltaP `-2.6511` edge `0.0825` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.1414` n `80` status `ready` deltaP `1.6667` edge `-0.0527` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6113` n `92` status `ready` deltaP `-15.3698` edge `0.0304` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.7835` n `92` status `ready` deltaP `-9.1132` edge `0.0069` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8601` n `92` status `ready` deltaP `-3.8922` edge `-0.036` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2051` n `92` status `ready` deltaP `-8.3963` edge `-0.0279` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.2686` n `92` status `ready` deltaP `4.0164` edge `0.1595` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4787` n `92` status `ready` deltaP `-13.3494` edge `-0.1112` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6892` n `92` status `ready` deltaP `-12.6856` edge `-0.2301` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.5971` n `80` status `ready` deltaP `-19.9306` edge `-0.0802` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
