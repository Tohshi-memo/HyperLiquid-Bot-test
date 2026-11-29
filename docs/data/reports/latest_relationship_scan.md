# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T17:52:32.469886+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9014`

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

- `market_context_high->equity_24h` score `3.4329` n `67` status `ready` deltaP `15.7702` edge `0.2006` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5793` n `67` status `ready` deltaP `13.166` edge `0.0132` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4422` n `67` status `ready` deltaP `13.3136` edge `0.0083` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0831` n `87` status `ready` deltaP `6.0169` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0105` n `67` status `ready` deltaP `26.3578` edge `-0.0214` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.3746` n `87` status `ready` deltaP `1.3232` edge `-0.001` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3886` n `87` status `ready` deltaP `-1.4729` edge `0.0071` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.6353` n `87` status `ready` deltaP `2.1114` edge `0.0066` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6478` n `87` status `ready` deltaP `-3.9215` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.7357` n `67` status `ready` deltaP `3.6924` edge `-0.0142` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1064` n `87` status `ready` deltaP `-1.6174` edge `-0.038` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1409` n `87` status `ready` deltaP `-13.511` edge `-0.0096` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3366` n `87` status `ready` deltaP `-7.22` edge `-0.0526` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4137` n `87` status `ready` deltaP `-23.0481` edge `0.002` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9089` n `87` status `ready` deltaP `-8.4559` edge `-0.0657` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.2159` n `87` status `ready` deltaP `-2.2183` edge `-0.0486` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6638` n `87` status `ready` deltaP `-11.6732` edge `-0.1378` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.8437` n `87` status `ready` deltaP `-20.2919` edge `-0.3857` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.997` n `67` status `ready` deltaP `-28.5137` edge `-0.459` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
