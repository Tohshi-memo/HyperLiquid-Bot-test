# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T17:37:31.914105+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->equity_24h` score `4.7372` n `80` status `ready` deltaP `16.25` edge `0.3061` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3319` n `80` status `ready` deltaP `27.6042` edge `0.0103` maxDD `0.0`
- `market_context_high->index_24h` score `1.0509` n `80` status `ready` deltaP `13.6458` edge `0.0493` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2402` n `92` status `ready` deltaP `8.3181` edge `-0.0006` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.3466` n `80` status `ready` deltaP `7.0139` edge `-0.0026` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4369` n `92` status `ready` deltaP `-2.2455` edge `0.0052` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5496` n `92` status `ready` deltaP `-1.2757` edge `-0.0037` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6362` n `92` status `ready` deltaP `-4.12` edge `-0.0029` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6408` n `92` status `ready` deltaP `-2.0612` edge `0.0052` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.017` n `92` status `ready` deltaP `-1.299` edge `-0.0093` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.2691` n `92` status `ready` deltaP `-4.1755` edge `0.0688` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.274` n `80` status `ready` deltaP `1.6667` edge `-0.0697` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6239` n `92` status `ready` deltaP `-15.5223` edge `0.0298` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8287` n `92` status `ready` deltaP `-10.0278` edge `0.0072` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.842` n `92` status `ready` deltaP `-4.3413` edge `-0.0315` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2401` n `92` status `ready` deltaP `-9.2945` edge `-0.0264` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.4859` n `92` status `ready` deltaP `4.3213` edge `0.1296` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4834` n `92` status `ready` deltaP `-13.9482` edge `-0.1076` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.8488` n `92` status `ready` deltaP `-12.3807` edge `-0.2526` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.5104` n `80` status `ready` deltaP `-19.9306` edge `-0.1973` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
