# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T10:52:26.930733+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8514`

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

- `market_context_high->equity_24h` score `6.8661` n `80` status `ready` deltaP `18.6806` edge `0.4673` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4881` n `80` status `ready` deltaP `29.1667` edge `0.0129` maxDD `0.0`
- `market_context_high->index_24h` score `1.4037` n `80` status `ready` deltaP `16.0764` edge `0.0625` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.269` n `92` status `ready` deltaP `8.7672` edge `0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4462` n `92` status `ready` deltaP `-2.5449` edge `0.006` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5559` n `92` status `ready` deltaP `-0.8266` edge `-0.0075` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.625` n `80` status `ready` deltaP `3.7153` edge `-0.0163` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6409` n `92` status `ready` deltaP `-3.8206` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8422` n `92` status `ready` deltaP `-4.0429` edge `-0.0074` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9954` n `92` status `ready` deltaP `-1.299` edge `-0.0075` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.0937` n `80` status `ready` deltaP `2.0139` edge `-0.0489` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5489` n `92` status `ready` deltaP `-15.3698` edge `0.0384` maxDD `-1.0946`
- `market_context_high->equity_4h` score `-1.8246` n `92` status `ready` deltaP `-4.328` edge `-0.0014` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9377` n `92` status `ready` deltaP `-10.6376` edge `-0.0027` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0329` n `92` status `ready` deltaP `-3.8922` edge `-0.0504` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3158` n `92` status `ready` deltaP `-8.546` edge `-0.0411` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.7939` n `92` status `ready` deltaP `2.6445` edge `0.1013` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5819` n `92` status `ready` deltaP `-13.3494` edge `-0.1198` maxDD `-16.8423`
- `market_context_high->crypto_major_24h` score `-9.0282` n `80` status `ready` deltaP `-18.0208` edge `-0.02` maxDD `-63.3858`
- `market_context_high->crypto_alt_4h` score `-9.0831` n `92` status `ready` deltaP `-13.6003` edge `-0.2745` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
