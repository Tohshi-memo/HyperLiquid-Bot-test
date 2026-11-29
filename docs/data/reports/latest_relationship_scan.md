# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T12:37:54.292947+00:00`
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

- `market_context_high->equity_24h` score `0.9166` n `59` status `ready` deltaP `13.3416` edge `0.0071` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3566` n `59` status `ready` deltaP `28.587` edge `0.0108` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.2626` n `87` status `ready` deltaP `8.2198` edge `0.001` maxDD `-0.1042`
- `market_context_high->index_24h` score `0.1908` n `59` status `ready` deltaP `11.0846` edge `-0.0053` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1718` n `59` status `ready` deltaP `8.8336` edge `0.0035` maxDD `-0.8958`
- `market_context_high->fx_4h` score `-0.0065` n `78` status `ready` deltaP `4.8233` edge `0.0066` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3411` n `87` status `ready` deltaP `-0.5747` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3652` n `87` status `ready` deltaP `1.4729` edge `-0.0008` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.4965` n `78` status `ready` deltaP `0.7622` edge `0.0047` maxDD `-0.5413`
- `market_context_high->index_1h` score `-0.6376` n `87` status `ready` deltaP `-3.7718` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7562` n `59` status `ready` deltaP `3.6017` edge `-0.0307` maxDD `-1.2203`
- `market_context_high->equity_1h` score `-1.0269` n `87` status `ready` deltaP `-0.8689` edge `-0.0328` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2212` n `87` status `ready` deltaP `-6.6212` edge `-0.0418` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.2427` n `78` status `ready` deltaP `-19.9383` edge `0.0032` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.5035` n `78` status `ready` deltaP `-14.9546` edge `-0.1458` maxDD `-6.9605`
- `market_context_high->index_4h` score `-3.8651` n `78` status `ready` deltaP `-19.1682` edge `-0.0195` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3797` n `87` status `ready` deltaP `-10.0265` edge `-0.1251` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.954` n `78` status `ready` deltaP `-7.7626` edge `-0.2173` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-18.4252` n `78` status `ready` deltaP `-26.626` edge `-0.5586` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.7921` n `59` status `ready` deltaP `-36.3995` edge `-0.7449` maxDD `-62.2759`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
