# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T09:07:53.486507+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8032`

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

- `market_context_high->commodity_24h` score `1.4607` n `92` status `ready` deltaP `25.1509` edge `0.0464` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.325` n `116` status `ready` deltaP `10.381` edge `0.0008` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.2261` n `92` status `ready` deltaP `4.8384` edge `0.0016` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2272` n `116` status `ready` deltaP `6.5496` edge `-0.0018` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5489` n `116` status `ready` deltaP `-2.5449` edge `-0.0022` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5836` n `116` status `ready` deltaP `-2.0958` edge `-0.0047` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6812` n `116` status `ready` deltaP `10.8126` edge `0.3177` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.7904` n `92` status `ready` deltaP `10.93` edge `0.0055` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9164` n `116` status `ready` deltaP `-6.5197` edge `-0.0113` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.959` n `116` status `ready` deltaP `-1.2286` edge `-0.0217` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.2144` n `116` status `ready` deltaP `0.8516` edge `0.0423` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5232` n `116` status `ready` deltaP `-12.5263` edge `0.0228` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6052` n `116` status `ready` deltaP `-5.2447` edge `0.028` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6896` n `116` status `ready` deltaP `-7.0069` edge `0.0049` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.1874` n `116` status `ready` deltaP `-9.6878` edge `-0.0245` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-2.2121` n `92` status `ready` deltaP `7.4426` edge `-0.2143` maxDD `-0.2397`
- `market_context_high->crypto_alt_1h` score `-2.6645` n `116` status `ready` deltaP `-7.387` edge `-0.036` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-2.8642` n `116` status `ready` deltaP `0.8674` edge `-0.2378` maxDD `-0.2001`
- `market_context_high->metal_24h` score `-3.4917` n `92` status `ready` deltaP `-6.9746` edge `-0.2197` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.4575` n `116` status `ready` deltaP `-1.7188` edge `-0.0171` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
