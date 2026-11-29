# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T13:07:30.387374+00:00`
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

- `market_context_high->equity_24h` score `0.9615` n `61` status `ready` deltaP `14.0085` edge `0.0064` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3642` n `61` status `ready` deltaP `28.6288` edge `0.0115` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.2673` n `61` status `ready` deltaP `10.4451` edge `0.005` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2548` n `87` status `ready` deltaP `8.0701` edge `0.001` maxDD `-0.1042`
- `market_context_high->index_24h` score `0.2363` n `61` status `ready` deltaP `11.5779` edge `-0.0048` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.0639` n `80` status `ready` deltaP `3.75` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3395` n `87` status `ready` deltaP `-0.5747` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3574` n `87` status `ready` deltaP `1.6226` edge `-0.0008` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.551` n `80` status `ready` deltaP `-0.1829` edge `0.0042` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.9523` n `61` status `ready` deltaP `1.7816` edge `-0.0338` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.0363` n `87` status `ready` deltaP `-1.0186` edge `-0.033` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2188` n `87` status `ready` deltaP `-6.6212` edge `-0.0415` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.2768` n `80` status `ready` deltaP `-20.5793` edge `0.0031` maxDD `-2.9572`
- `market_context_high->index_4h` score `-2.4115` n `80` status `ready` deltaP `-17.4695` edge `-0.0179` maxDD `-0.984`
- `market_context_high->equity_4h` score `-3.3322` n `80` status `ready` deltaP `-13.3841` edge `-0.1343` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-5.3988` n `87` status `ready` deltaP `-10.1762` edge `-0.1257` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.6012` n `80` status `ready` deltaP `-6.128` edge `-0.1988` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-17.9742` n `80` status `ready` deltaP `-24.5427` edge `-0.5349` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.8616` n `61` status `ready` deltaP `-36.4413` edge `-0.7282` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
