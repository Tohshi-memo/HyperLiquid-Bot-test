# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T10:37:25.624347+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8768`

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

- `market_context_high->equity_24h` score `6.5869` n `79` status `ready` deltaP `18.4907` edge `0.4453` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5056` n `79` status `ready` deltaP `29.3403` edge `0.0132` maxDD `0.0`
- `market_context_high->index_24h` score `1.349` n `79` status `ready` deltaP `15.8865` edge `0.0592` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.269` n `92` status `ready` deltaP `8.7672` edge `0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4439` n `92` status `ready` deltaP `-2.5449` edge `0.0063` maxDD `-0.366`
- `market_context_high->fx_24h` score `-0.5343` n `79` status `ready` deltaP `4.3799` edge `-0.0149` maxDD `-1.6243`
- `market_context_high->metal_1h` score `-0.5551` n `92` status `ready` deltaP `-0.8266` edge `-0.0074` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6402` n `92` status `ready` deltaP `-3.8206` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8587` n `92` status `ready` deltaP `-4.1954` edge `-0.0085` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.993` n `92` status `ready` deltaP `-1.299` edge `-0.0073` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1115` n `79` status `ready` deltaP `1.7603` edge `-0.0495` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5474` n `92` status `ready` deltaP `-15.3698` edge `0.0386` maxDD `-1.0946`
- `market_context_high->equity_4h` score `-1.8957` n `92` status `ready` deltaP `-4.4804` edge `-0.0095` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9518` n `92` status `ready` deltaP `-10.79` edge `-0.0035` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0125` n `92` status `ready` deltaP `-3.7425` edge `-0.0497` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3127` n `92` status `ready` deltaP `-8.546` edge `-0.0407` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.8681` n `92` status `ready` deltaP `2.492` edge `0.0928` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5735` n `92` status `ready` deltaP `-13.3494` edge `-0.1191` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1322` n `92` status `ready` deltaP `-13.6003` edge `-0.2808` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.3522` n `79` status `ready` deltaP `-18.7016` edge `-0.057` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
