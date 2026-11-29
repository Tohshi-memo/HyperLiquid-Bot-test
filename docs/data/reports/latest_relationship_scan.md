# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T17:37:29.963965+00:00`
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

- `market_context_high->equity_24h` score `3.1327` n `66` status `ready` deltaP `15.4988` edge `0.1774` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5288` n `66` status `ready` deltaP `12.8946` edge `0.0108` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.414` n `66` status `ready` deltaP `12.8314` edge `0.0079` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.254` n `87` status `ready` deltaP `8.0701` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0819` n `87` status `ready` deltaP `6.0169` edge `0.0063` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0128` n `66` status `ready` deltaP `26.3731` edge `-0.0218` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.3668` n `87` status `ready` deltaP `1.4729` edge `-0.001` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.38` n `87` status `ready` deltaP `-1.3232` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.6207` n `87` status `ready` deltaP `2.2638` edge `0.0068` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6555` n `87` status `ready` deltaP `-4.0712` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7737` n `66` status `ready` deltaP `3.1723` edge `-0.0156` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1056` n `87` status `ready` deltaP `-1.6174` edge `-0.0379` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.133` n `87` status `ready` deltaP `-13.3585` edge `-0.0096` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.335` n `87` status `ready` deltaP `-7.22` edge `-0.0524` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.405` n `87` status `ready` deltaP `-22.8956` edge `0.0021` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9017` n `87` status `ready` deltaP `-8.4559` edge `-0.0651` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.1955` n `87` status `ready` deltaP `-2.0658` edge `-0.047` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6422` n `87` status `ready` deltaP `-11.5235` edge `-0.137` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.8135` n `87` status `ready` deltaP `-20.1394` edge `-0.3842` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.5783` n `66` status `ready` deltaP `-29.7349` edge `-0.4993` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
