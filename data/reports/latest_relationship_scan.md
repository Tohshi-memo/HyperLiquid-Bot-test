# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T13:22:24.247649+00:00`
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

- `market_context_high->equity_24h` score `1.0277` n `62` status `ready` deltaP `14.3258` edge `0.0098` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3648` n `62` status `ready` deltaP `28.6403` edge `0.0115` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.3126` n `62` status `ready` deltaP `11.2119` edge `0.0057` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.2664` n `62` status `ready` deltaP `11.8952` edge `-0.0044` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2626` n `87` status `ready` deltaP `8.2198` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_4h` score `-0.092` n `81` status `ready` deltaP `3.2388` edge `0.0062` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3395` n `87` status `ready` deltaP `-0.5747` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3652` n `87` status `ready` deltaP `1.4729` edge `-0.0008` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5173` n `81` status `ready` deltaP `0.4498` edge `0.0043` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.0394` n `87` status `ready` deltaP `-1.0186` edge `-0.0334` maxDD `-3.7783`
- `market_context_high->metal_24h` score `-1.0396` n `62` status `ready` deltaP `0.924` edge `-0.0347` maxDD `-1.3792`
- `market_context_high->crypto_major_1h` score `-2.2329` n `87` status `ready` deltaP `-6.6212` edge `-0.0433` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.2952` n `81` status `ready` deltaP `-20.8879` edge `0.0028` maxDD `-2.9572`
- `market_context_high->index_4h` score `-2.3611` n `81` status `ready` deltaP `-16.6516` edge `-0.0169` maxDD `-0.984`
- `market_context_high->equity_4h` score `-3.2281` n `81` status `ready` deltaP `-12.6279` edge `-0.126` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-5.4156` n `87` status `ready` deltaP `-10.1762` edge `-0.1271` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-8.2659` n `81` status `ready` deltaP `-5.341` edge `-0.1761` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-17.6335` n `81` status `ready` deltaP `-23.5396` edge `-0.5132` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.4306` n `62` status `ready` deltaP `-35.0135` edge `-0.7018` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
