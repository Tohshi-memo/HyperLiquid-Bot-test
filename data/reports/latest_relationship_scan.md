# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T12:07:26.416756+00:00`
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

- `market_context_high->equity_24h` score `6.7089` n `80` status `ready` deltaP `18.6806` edge `0.4542` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3647` n `80` status `ready` deltaP `28.2986` edge `0.0084` maxDD `0.0`
- `market_context_high->index_24h` score `1.3929` n `80` status `ready` deltaP `16.0764` edge `0.0616` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2605` n `92` status `ready` deltaP `8.6175` edge `0.0` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4252` n `92` status `ready` deltaP `-2.2455` edge `0.0067` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.566` n `92` status `ready` deltaP `-0.9763` edge `-0.0078` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.6211` n `80` status `ready` deltaP `3.7153` edge `-0.0158` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6604` n `92` status `ready` deltaP `-4.12` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7635` n `92` status `ready` deltaP `-3.2807` edge `-0.0024` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0074` n `92` status `ready` deltaP `-1.299` edge `-0.0085` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1457` n `80` status `ready` deltaP `1.4931` edge `-0.0521` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.4964` n `92` status `ready` deltaP `-3.5658` edge `0.0356` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.577` n `92` status `ready` deltaP `-15.3698` edge `0.0348` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8645` n `92` status `ready` deltaP `-9.8754` edge `0.0016` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1108` n `92` status `ready` deltaP `-4.3413` edge `-0.0539` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3096` n `92` status `ready` deltaP `-8.546` edge `-0.0403` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.4968` n `92` status `ready` deltaP `3.4067` edge `0.1343` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5699` n `92` status `ready` deltaP `-13.1997` edge `-0.1198` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.8768` n `92` status `ready` deltaP `-13.1429` edge `-0.2511` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.3354` n `80` status `ready` deltaP `-18.8889` edge `-0.0536` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
