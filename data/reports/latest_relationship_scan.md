# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T19:07:29.547446+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8488`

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

- `market_context_high->equity_24h` score `3.9015` n `80` status `ready` deltaP `15.2083` edge `0.2434` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5125` n `80` status `ready` deltaP `28.6458` edge `0.0184` maxDD `0.0`
- `market_context_high->index_24h` score `0.9052` n `80` status `ready` deltaP `12.6042` edge `0.0441` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2992` n `95` status `ready` deltaP `9.3917` edge `-0.0002` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2488` n `80` status `ready` deltaP `8.0556` edge `0.003` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.5635` n `95` status `ready` deltaP `-3.6747` edge `-0.0002` maxDD `-0.47`
- `market_context_high->metal_1h` score `-0.6159` n `95` status `ready` deltaP `-2.3322` edge `-0.0047` maxDD `-0.6972`
- `market_context_high->index_1h` score `-0.631` n `95` status `ready` deltaP `-3.9741` edge `-0.0032` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6835` n `92` status `ready` deltaP `-2.671` edge `0.0038` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9878` n `92` status `ready` deltaP `-0.9941` edge `-0.0089` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.3371` n `80` status `ready` deltaP `1.6667` edge `-0.0778` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3669` n `92` status `ready` deltaP `-4.4804` edge `0.0583` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6138` n `92` status `ready` deltaP `-15.5223` edge `0.0311` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8413` n `92` status `ready` deltaP `-10.1802` edge `0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0559` n `95` status `ready` deltaP `-6.2196` edge `-0.0368` maxDD `-3.7783`
- `market_context_high->unknown_4h` score `-2.5505` n `92` status `ready` deltaP `1.7895` edge `-0.2178` maxDD `-0.2001`
- `market_context_high->crypto_major_4h` score `-2.5829` n `92` status `ready` deltaP `4.0164` edge `0.1192` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.7246` n `95` status `ready` deltaP `-10.7485` edge `-0.0399` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.5271` n `95` status `ready` deltaP `-14.2247` edge `-0.1094` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0328` n `92` status `ready` deltaP `-13.1429` edge `-0.2711` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
