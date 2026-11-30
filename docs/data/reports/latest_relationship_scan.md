# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T16:22:37.701700+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8312`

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

- `market_context_high->equity_24h` score `5.5099` n `80` status `ready` deltaP `17.1181` edge `0.3647` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.2037` n `80` status `ready` deltaP `26.7361` edge `0.0054` maxDD `0.0`
- `market_context_high->index_24h` score `1.1779` n `80` status `ready` deltaP `14.5139` edge `0.0541` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2402` n `92` status `ready` deltaP `8.3181` edge `-0.0006` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.4276` n `80` status `ready` deltaP `6.1458` edge `-0.0072` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4852` n `92` status `ready` deltaP `-2.8443` edge `0.003` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5309` n `92` status `ready` deltaP `-0.9763` edge `-0.0033` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6113` n `92` status `ready` deltaP `-3.6709` edge `-0.0027` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6385` n `92` status `ready` deltaP `-2.0612` edge `0.0055` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0266` n `92` status `ready` deltaP `-1.299` edge `-0.0101` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.1367` n `92` status `ready` deltaP `-3.4133` edge `0.0807` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.2147` n `80` status `ready` deltaP `1.6667` edge `-0.0621` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6476` n `92` status `ready` deltaP `-15.8272` edge `0.0288` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.7665` n `92` status `ready` deltaP `-3.8922` edge `-0.0282` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.801` n `92` status `ready` deltaP `-9.5705` edge `0.0077` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.1551` n `92` status `ready` deltaP `-8.6957` edge `-0.0195` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.4103` n `92` status `ready` deltaP `4.3213` edge `0.1393` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3503` n `92` status `ready` deltaP `-13.3494` edge `-0.1005` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.7521` n `92` status `ready` deltaP `-12.3807` edge `-0.2402` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.2429` n `80` status `ready` deltaP `-19.9306` edge `-0.163` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
