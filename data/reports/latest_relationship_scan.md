# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T11:07:29.979226+00:00`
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

- `market_context_high->equity_24h` score `6.8181` n `80` status `ready` deltaP `18.6806` edge `0.4633` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.461` n `80` status `ready` deltaP `28.9931` edge `0.0118` maxDD `0.0`
- `market_context_high->index_24h` score `1.3989` n `80` status `ready` deltaP `16.0764` edge `0.0621` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.269` n `92` status `ready` deltaP `8.7672` edge `0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4377` n `92` status `ready` deltaP `-2.3952` edge `0.0061` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5652` n `92` status `ready` deltaP `-0.9763` edge `-0.0077` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.6242` n `80` status `ready` deltaP `3.7153` edge `-0.0162` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6495` n `92` status `ready` deltaP `-3.9703` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8272` n `92` status `ready` deltaP `-3.8905` edge `-0.0065` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9966` n `92` status `ready` deltaP `-1.299` edge `-0.0076` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1105` n `80` status `ready` deltaP `1.8403` edge `-0.0499` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5505` n `92` status `ready` deltaP `-15.3698` edge `0.0382` maxDD `-1.0946`
- `market_context_high->equity_4h` score `-1.7816` n `92` status `ready` deltaP `-4.1755` edge `0.0031` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.925` n `92` status `ready` deltaP `-10.4851` edge `-0.0021` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0569` n `92` status `ready` deltaP `-4.0419` edge `-0.0514` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3189` n `92` status `ready` deltaP `-8.546` edge `-0.0415` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.7391` n `92` status `ready` deltaP `2.7969` edge `0.1073` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5903` n `92` status `ready` deltaP `-13.3494` edge `-0.1205` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0393` n `92` status `ready` deltaP `-13.4478` edge `-0.2699` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.1043` n `80` status `ready` deltaP `-18.1944` edge `-0.0286` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
