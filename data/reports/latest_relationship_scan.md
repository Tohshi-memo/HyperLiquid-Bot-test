# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T17:22:27.612191+00:00`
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

- `market_context_high->equity_24h` score `4.8855` n `80` status `ready` deltaP `16.4236` edge `0.3173` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3072` n `80` status `ready` deltaP `27.4306` edge `0.0094` maxDD `0.0`
- `market_context_high->index_24h` score `1.0756` n `80` status `ready` deltaP `13.8194` edge `0.0502` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2488` n `92` status `ready` deltaP `8.4678` edge `-0.0005` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.3627` n `80` status `ready` deltaP `6.8403` edge `-0.0035` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4361` n `92` status `ready` deltaP `-2.2455` edge `0.0053` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.541` n `92` status `ready` deltaP `-1.126` edge `-0.0036` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6277` n `92` status `ready` deltaP `-3.9703` edge `-0.0028` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6393` n `92` status `ready` deltaP `-2.0612` edge `0.0054` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0182` n `92` status `ready` deltaP `-1.299` edge `-0.0094` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.237` n `92` status `ready` deltaP `-4.0231` edge `0.0719` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.2623` n `80` status `ready` deltaP `1.6667` edge `-0.0682` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6255` n `92` status `ready` deltaP `-15.5223` edge `0.0296` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8192` n `92` status `ready` deltaP `-9.8754` edge `0.0074` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.836` n `92` status `ready` deltaP `-4.3413` edge `-0.031` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2206` n `92` status `ready` deltaP `-9.1448` edge `-0.0249` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.468` n `92` status `ready` deltaP `4.3213` edge `0.1319` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4762` n `92` status `ready` deltaP `-13.9482` edge `-0.107` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.8278` n `92` status `ready` deltaP `-12.3807` edge `-0.2499` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.4605` n `80` status `ready` deltaP `-19.9306` edge `-0.1909` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
