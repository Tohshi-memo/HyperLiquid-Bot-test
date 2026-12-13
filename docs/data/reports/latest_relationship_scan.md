# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T03:37:34.807515+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10030`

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

- `market_context_high->unknown_24h` score `941.0058` n `33` status `ready` deltaP `2.2569` edge `78.4021` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.0482` n `52` status `ready` deltaP `4.4793` edge `15.568` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.685` n `33` status `ready` deltaP `40.2778` edge `2.1219` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.9518` n `33` status `ready` deltaP `36.7266` edge `1.0915` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `6.5172` n `33` status `ready` deltaP `14.9306` edge `0.6902` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2025` n `52` status `ready` deltaP `14.7748` edge `0.2191` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9565` n `33` status `ready` deltaP `22.1118` edge `0.1377` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.7766` n `52` status `ready` deltaP `10.6239` edge `0.4917` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.7379` n `33` status `ready` deltaP `33.3965` edge `0.0427` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1808` n `52` status `ready` deltaP `21.2476` edge `0.0607` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0699` n `52` status `ready` deltaP `27.2631` edge `0.0219` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7805` n `33` status `ready` deltaP `12.9735` edge `0.1888` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9381` n `52` status `ready` deltaP `8.7402` edge `0.0625` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.4149` n `52` status `ready` deltaP `1.7504` edge `0.1094` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2958` n `52` status `ready` deltaP `14.4518` edge `0.0013` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2261` n `52` status `ready` deltaP `9.9148` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5819` n `52` status `ready` deltaP `-4.445` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7696` n `52` status `ready` deltaP `-0.1877` edge `0.0072` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.1749` n `52` status `ready` deltaP `-3.084` edge `0.0042` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.862` n `52` status `ready` deltaP `-14.187` edge `-0.0031` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
