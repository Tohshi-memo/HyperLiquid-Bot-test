# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T11:52:35.128737+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8060`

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

- `market_context_high->unknown_4h` score `28.6742` n `116` status `ready` deltaP `0.8674` edge `2.3904` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.7383` n `92` status `ready` deltaP `27.0607` edge `0.0568` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3507` n `116` status `ready` deltaP `10.8301` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2272` n `116` status `ready` deltaP `6.5496` edge `-0.0018` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.5217` n `92` status `ready` deltaP `2.9287` edge `-0.0103` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5516` n `116` status `ready` deltaP `-1.6467` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6143` n `116` status `ready` deltaP `-3.5928` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7791` n `92` status `ready` deltaP `11.1036` edge `0.0058` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.8663` n `116` status `ready` deltaP `9.5931` edge `0.3021` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.9281` n `116` status `ready` deltaP `-6.6694` edge `-0.0118` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.1079` n `116` status `ready` deltaP `-2.2765` edge `-0.0338` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4106` n `116` status `ready` deltaP `-11.1544` edge `0.0281` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.5339` n `116` status `ready` deltaP `-0.6728` edge `0.0115` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.6441` n `116` status `ready` deltaP `-5.5441` edge `0.025` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7756` n `116` status `ready` deltaP `-8.2264` edge `0.002` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.2708` n `116` status `ready` deltaP `-10.1451` edge `-0.0284` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.769` n `116` status `ready` deltaP `-8.4349` edge `-0.0424` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.7126` n `92` status `ready` deltaP `-8.5371` edge `-0.2376` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-4.0281` n `92` status `ready` deltaP `5.5329` edge `-0.3529` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.7131` n `116` status `ready` deltaP `-3.2432` edge `-0.0397` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
