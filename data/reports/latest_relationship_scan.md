# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T21:37:23.856195+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6111`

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

- `market_context_high->unknown_4h` score `294.1691` n `116` status `ready` deltaP `1.6296` edge `24.5099` maxDD `-0.2004`
- `market_context_high->equity_24h` score `5.5179` n `116` status `ready` deltaP `12.7455` edge `0.3945` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `5.1982` n `116` status `ready` deltaP `15.7747` edge `1.5786` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.1129` n `116` status `ready` deltaP `38.6135` edge `0.261` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.193` n `116` status `ready` deltaP `17.2151` edge `0.6435` maxDD `-24.836`
- `market_context_high->index_24h` score `1.2139` n `116` status `ready` deltaP `13.6135` edge `0.0631` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4441` n `116` status `ready` deltaP `12.4768` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.1501` n `116` status `ready` deltaP `17.1397` edge `0.0462` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1642` n `116` status `ready` deltaP `7.3118` edge `0.0012` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2947` n `116` status `ready` deltaP `2.6946` edge `0.0004` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.5685` n `116` status `ready` deltaP `2.2403` edge `0.111` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.6002` n `116` status `ready` deltaP `-3.7425` edge `-0.0008` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8128` n `116` status `ready` deltaP `-1.3983` edge `0.0397` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9444` n `116` status `ready` deltaP `-6.6694` edge `-0.0139` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.9736` n `116` status `ready` deltaP `-2.6894` edge `-0.0141` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0575` n `116` status `ready` deltaP `-0.9777` edge `0.0741` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8308` n `116` status `ready` deltaP `-10.8179` edge `0.0122` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-1.9468` n `116` status `ready` deltaP `-3.3451` edge `0.0282` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8286` n `116` status `ready` deltaP `-15.6329` edge `-0.0383` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6084` n `116` status `ready` deltaP `3.0472` edge `-0.1378` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
