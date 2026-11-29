# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T11:37:28.310320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9059`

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

- `market_context_high->equity_24h` score `0.9734` n `55` status `ready` deltaP `11.8624` edge `0.0217` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.3132` n `55` status `ready` deltaP `11.8372` edge `0.0016` maxDD `-0.8958`
- `market_context_high->commodity_24h` score `0.3034` n `55` status `ready` deltaP `28.4185` edge `0.0051` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.267` n `86` status `ready` deltaP `8.2892` edge `0.0011` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1892` n `74` status `ready` deltaP `7.1935` edge `0.0074` maxDD `-0.1673`
- `market_context_high->index_24h` score `0.0725` n `55` status `ready` deltaP `9.6054` edge `-0.0053` maxDD `-0.2158`
- `market_context_high->metal_24h` score `-0.3317` n `55` status `ready` deltaP `7.7147` edge `-0.0238` maxDD `-0.9462`
- `market_context_high->commodity_1h` score `-0.3569` n `86` status `ready` deltaP `-0.8634` edge `0.0071` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.3571` n `74` status `ready` deltaP `2.8551` edge `0.0074` maxDD `-0.4441`
- `market_context_high->metal_1h` score `-0.3749` n `86` status `ready` deltaP `1.3473` edge `-0.0012` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6626` n `86` status `ready` deltaP `-4.2369` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.0344` n `86` status `ready` deltaP `-0.8181` edge `-0.0341` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1721` n `74` status `ready` deltaP `-18.5523` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.2881` n `86` status `ready` deltaP `-6.6773` edge `-0.05` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-3.6305` n `74` status `ready` deltaP `-16.5417` edge `-0.1515` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0798` n `74` status `ready` deltaP `-21.6423` edge `-0.0209` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.4624` n `86` status `ready` deltaP `-10.3259` edge `-0.13` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.9955` n `74` status `ready` deltaP `-8.7467` edge `-0.2268` maxDD `-23.828`
- `market_context_high->crypto_alt_4h` score `-18.7505` n `74` status `ready` deltaP `-28.2753` edge `-0.5875` maxDD `-51.5896`
- `market_context_high->crypto_major_24h` score `-23.3604` n `55` status `ready` deltaP `-36.231` edge `-0.7653` maxDD `-59.1888`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
