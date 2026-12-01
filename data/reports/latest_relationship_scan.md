# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T05:22:25.897044+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7932`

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

- `market_context_high->commodity_24h` score `1.1186` n `92` status `ready` deltaP `22.7204` edge `0.0341` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3343` n `116` status `ready` deltaP `10.5307` edge `0.001` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.1838` n `92` status `ready` deltaP `7.4426` edge `0.0184` maxDD `-0.2158`
- `market_context_high->equity_24h` score `0.1526` n `92` status `ready` deltaP `10.0468` edge `-0.0346` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.2509` n `116` status `ready` deltaP `6.2447` edge `-0.0028` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.4428` n `116` status `ready` deltaP `11.4224` edge `0.3442` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.5021` n `116` status `ready` deltaP `-1.7964` edge `-0.0012` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.3952` edge `-0.0054` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8424` n `116` status `ready` deltaP `-5.4718` edge `-0.0088` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8468` n `116` status `ready` deltaP `-0.4801` edge `-0.0123` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.9388` n `116` status `ready` deltaP `1.1565` edge `0.0756` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-0.9609` n `92` status `ready` deltaP `8.3258` edge `0.001` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5077` n `116` status `ready` deltaP `-4.4962` edge `0.0355` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5162` n `116` status `ready` deltaP `-12.5263` edge `0.0237` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6371` n `116` status `ready` deltaP `-6.7021` edge `0.0096` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9365` n `116` status `ready` deltaP `-7.7061` edge `-0.0168` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5663` n `116` status `ready` deltaP `-6.7882` edge `-0.0274` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.331` n `92` status `ready` deltaP `-6.9746` edge `-0.1991` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.124` n `116` status `ready` deltaP `-1.1091` edge `0.0216` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.1387` n `92` status `ready` deltaP `-16.6818` edge `-0.2995` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
