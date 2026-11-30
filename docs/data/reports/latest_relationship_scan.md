# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T21:52:26.669481+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8368`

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

- `market_context_high->unknown_4h` score `28.1536` n `94` status `ready` deltaP `1.5308` edge `2.3426` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.9184` n `80` status `ready` deltaP `30.5556` edge `0.0395` maxDD `0.0`
- `market_context_high->equity_24h` score `2.3831` n `80` status `ready` deltaP `13.2986` edge `0.1296` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6372` n `80` status `ready` deltaP `10.6944` edge `0.0345` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3151` n `106` status `ready` deltaP `8.2505` edge `-0.0004` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0746` n `80` status `ready` deltaP `9.9653` edge `0.0126` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.5539` n `106` status `ready` deltaP `-1.7964` edge `-0.0029` maxDD `-1.1581`
- `market_context_high->metal_4h` score `-0.7015` n `94` status `ready` deltaP `-3.0325` edge `0.0039` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.7226` n `106` status `ready` deltaP `-5.57` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8424` n `106` status `ready` deltaP `-5.8553` edge `-0.0067` maxDD `-0.981`
- `market_context_high->fx_4h` score `-0.9725` n `94` status `ready` deltaP `-0.2919` edge `-0.0081` maxDD `-1.3462`
- `market_context_high->equity_4h` score `-1.3593` n `94` status `ready` deltaP `-4.2586` edge `0.0578` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4385` n `80` status `ready` deltaP `1.6667` edge `-0.0908` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5772` n `94` status `ready` deltaP `-15.0428` edge `0.0326` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8736` n `94` status `ready` deltaP `-10.8005` edge `0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8756` n `106` status `ready` deltaP `-4.6407` edge `-0.0323` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.213` n `106` status `ready` deltaP `-9.3888` edge `-0.0223` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5926` n `94` status `ready` deltaP `3.9797` edge `0.1182` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.3854` n `106` status `ready` deltaP `-12.8488` edge `-0.092` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.9491` n `94` status `ready` deltaP `-12.4481` edge `-0.265` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
