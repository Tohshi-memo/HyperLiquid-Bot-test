# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T16:37:24.554339+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9055`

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

- `market_context_high->equity_24h` score `2.5512` n `65` status `ready` deltaP `15.2191` edge `0.1308` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.4536` n `65` status `ready` deltaP `12.6149` edge `0.0064` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.415` n `65` status `ready` deltaP `12.8499` edge `0.0079` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1196` n `87` status `ready` deltaP `6.4742` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `0.0788` n `65` status `ready` deltaP `26.9044` edge `-0.0136` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.3551` n `87` status `ready` deltaP `-0.8741` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.359` n `87` status `ready` deltaP `1.6226` edge `-0.001` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5587` n `87` status `ready` deltaP `2.8736` edge `0.0079` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6633` n `87` status `ready` deltaP `-4.2209` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.839` n `65` status `ready` deltaP `2.6362` edge `-0.0204` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.104` n `87` status `ready` deltaP `-1.6174` edge `-0.0377` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0958` n `87` status `ready` deltaP `-12.7488` edge `-0.0089` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3077` n `87` status `ready` deltaP `-6.9206` edge `-0.0509` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3876` n `87` status `ready` deltaP `-22.5908` edge `0.0023` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8489` n `87` status `ready` deltaP `-8.4559` edge `-0.0607` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.0993` n `87` status `ready` deltaP `-1.7609` edge `-0.0367` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5787` n `87` status `ready` deltaP `-11.0744` edge `-0.1347` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.6555` n `87` status `ready` deltaP `-19.5297` edge `-0.3751` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.2286` n `65` status `ready` deltaP `-30.9936` edge `-0.5451` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
