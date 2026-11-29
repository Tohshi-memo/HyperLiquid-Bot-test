# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T17:22:29.603007+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9010`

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

- `market_context_high->equity_24h` score `2.8248` n `65` status `ready` deltaP `15.2191` edge `0.1536` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.4752` n `65` status `ready` deltaP `12.6149` edge `0.0082` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.3848` n `65` status `ready` deltaP `12.329` edge `0.0075` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.254` n `87` status `ready` deltaP `8.0701` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0941` n `87` status `ready` deltaP `6.1694` edge `0.0063` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0107` n `65` status `ready` deltaP `26.3836` edge `-0.0216` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.359` n `87` status `ready` deltaP `1.6226` edge `-0.001` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.38` n `87` status `ready` deltaP `-1.3232` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.6049` n `87` status `ready` deltaP `2.4163` edge `0.0071` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6555` n `87` status `ready` deltaP `-4.0712` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8109` n `65` status `ready` deltaP `2.6362` edge `-0.0168` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.104` n `87` status `ready` deltaP `-1.6174` edge `-0.0377` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1235` n `87` status `ready` deltaP `-13.2061` edge `-0.0094` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.335` n `87` status `ready` deltaP `-7.22` edge `-0.0524` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4042` n `87` status `ready` deltaP `-22.8956` edge `0.0022` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8921` n `87` status `ready` deltaP `-8.4559` edge `-0.0643` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.1877` n `87` status `ready` deltaP `-2.0658` edge `-0.046` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6206` n `87` status `ready` deltaP `-11.3738` edge `-0.1362` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.7893` n `87` status `ready` deltaP `-19.987` edge `-0.3832` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.1266` n `65` status `ready` deltaP `-30.9936` edge `-0.5366` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
