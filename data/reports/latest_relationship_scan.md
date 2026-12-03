# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T14:52:34.212726+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7386`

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

- `market_context_high->unknown_4h` score `236.2902` n `116` status `ready` deltaP `0.2576` edge `19.6958` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.8287` n `116` status `ready` deltaP `37.7455` edge `0.2431` maxDD `-3.3879`
- `market_context_high->equity_24h` score `1.4138` n `116` status `ready` deltaP `8.2316` edge `0.0826` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `1.3703` n `116` status `ready` deltaP `13.709` edge `0.5614` maxDD `-24.836`
- `market_context_high->crypto_major_24h` score `0.9733` n `116` status `ready` deltaP `11.9552` edge `1.0624` maxDD `-63.3858`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.169` n `116` status `ready` deltaP `13.1045` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1601` n `116` status `ready` deltaP `22.1744` edge `0.0524` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0838` n `116` status `ready` deltaP `4.4121` edge `0.0163` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4301` n `116` status `ready` deltaP `0.2994` edge `-0.001` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6984` n `116` status `ready` deltaP `-5.0898` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9959` n `116` status `ready` deltaP `-6.9688` edge `-0.0185` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0603` n `116` status `ready` deltaP `-1.6519` edge `0.0739` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.0775` n `116` status `ready` deltaP `-5.5141` edge `0.0332` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2996` n `116` status `ready` deltaP `-3.9232` edge `-0.0474` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0474` n `116` status `ready` deltaP `-3.7216` edge `-0.034` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0511` n `116` status `ready` deltaP `-13.1045` edge `-0.0008` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5196` n `116` status `ready` deltaP `-8.2852` edge `-0.0123` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.2114` n `116` status `ready` deltaP `-17.4622` edge `-0.058` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9151` n `116` status `ready` deltaP `-1.4667` edge `-0.2166` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
