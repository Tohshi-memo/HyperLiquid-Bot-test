# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T00:22:38.531700+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8192`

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

- `market_context_high->unknown_4h` score `25.5872` n `104` status `ready` deltaP `1.4306` edge `2.1294` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.61` n `86` status `ready` deltaP `12.609` edge `0.1531` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.7943` n `86` status `ready` deltaP `25.315` edge `0.0279` maxDD `-1.7715`
- `market_context_high->index_24h` score `0.6252` n `86` status `ready` deltaP `10.0048` edge `0.0381` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3168` n `114` status `ready` deltaP `10.2689` edge `0.0005` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.5135` n `104` status `ready` deltaP `1.6886` edge `-0.0061` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5594` n `114` status `ready` deltaP `-2.8233` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.5931` n `86` status `ready` deltaP `8.0386` edge `0.0039` maxDD `-3.3485`
- `market_context_high->metal_1h` score `-0.7357` n `114` status `ready` deltaP `-4.2153` edge `-0.0035` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.7911` n `114` status `ready` deltaP `-1.0479` edge `-0.0028` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.9041` n `114` status `ready` deltaP `-1.4313` edge `-0.0133` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.1077` n `104` status `ready` deltaP `-1.3251` edge `0.0705` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-1.3219` n `104` status `ready` deltaP `7.9268` edge `0.2548` maxDD `-24.836`
- `market_context_high->metal_4h` score `-1.3524` n `104` status `ready` deltaP `-4.5967` edge `-0.0022` maxDD `-1.055`
- `market_context_high->crypto_major_1h` score `-1.6329` n `114` status `ready` deltaP `-5.883` edge `0.0287` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6348` n `104` status `ready` deltaP `-14.9273` edge `0.0245` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.7975` n `104` status `ready` deltaP `-9.3223` edge `0.0065` maxDD `-0.984`
- `market_context_high->metal_24h` score `-2.2828` n `86` status `ready` deltaP `-2.9554` edge `-0.1399` maxDD `-3.6452`
- `market_context_high->crypto_alt_1h` score `-2.7453` n `114` status `ready` deltaP `-8.2808` edge `-0.0404` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.4485` n `104` status `ready` deltaP `-6.7659` edge `-0.1105` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
