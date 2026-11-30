# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T11:22:28.323904+00:00`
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

- `market_context_high->equity_24h` score `6.7749` n `80` status `ready` deltaP `18.6806` edge `0.4597` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4364` n `80` status `ready` deltaP `28.8194` edge `0.0109` maxDD `0.0`
- `market_context_high->index_24h` score `1.3965` n `80` status `ready` deltaP `16.0764` edge `0.0619` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.269` n `92` status `ready` deltaP `8.7672` edge `0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4369` n `92` status `ready` deltaP `-2.3952` edge `0.0062` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.566` n `92` status `ready` deltaP `-0.9763` edge `-0.0078` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.6242` n `80` status `ready` deltaP `3.7153` edge `-0.0162` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6581` n `92` status `ready` deltaP `-4.12` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8107` n `92` status `ready` deltaP `-3.738` edge `-0.0054` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.999` n `92` status `ready` deltaP `-1.299` edge `-0.0078` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1258` n `80` status `ready` deltaP `1.6667` edge `-0.0507` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5544` n `92` status `ready` deltaP `-15.3698` edge `0.0377` maxDD `-1.0946`
- `market_context_high->equity_4h` score `-1.7191` n `92` status `ready` deltaP `-4.0231` edge `0.0101` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9109` n `92` status `ready` deltaP `-10.3327` edge `-0.0013` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0797` n `92` status `ready` deltaP `-4.1916` edge `-0.0523` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3182` n `92` status `ready` deltaP `-8.546` edge `-0.0414` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.6782` n `92` status `ready` deltaP `2.9493` edge `0.1141` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5879` n `92` status `ready` deltaP `-13.3494` edge `-0.1203` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0003` n `92` status `ready` deltaP `-13.4478` edge `-0.2649` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.1734` n `80` status `ready` deltaP `-18.3681` edge `-0.0363` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
