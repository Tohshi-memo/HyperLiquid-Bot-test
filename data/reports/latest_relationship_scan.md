# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T18:15:14.692844+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9090`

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

- `market_context_high->equity_24h` score `3.9796` n `69` status `ready` deltaP `16.2893` edge `0.2427` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6736` n `69` status `ready` deltaP `13.6851` edge `0.0176` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4941` n `69` status `ready` deltaP `14.221` edge `0.0089` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2696` n `87` status `ready` deltaP `8.3695` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0855` n `87` status `ready` deltaP `6.0169` edge `0.0066` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0034` n `69` status `ready` deltaP `26.3134` edge `-0.0202` maxDD `-10.1198`
- `market_context_high->commodity_1h` score `-0.3894` n `87` status `ready` deltaP `-1.4729` edge `0.007` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3917` n `87` status `ready` deltaP `1.0238` edge `-0.0012` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.64` n `87` status `ready` deltaP `-3.7718` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.6614` n `69` status `ready` deltaP `4.6875` edge `-0.0113` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.6633` n `87` status `ready` deltaP `1.8065` edge `0.0063` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1087` n `87` status `ready` deltaP `-1.6174` edge `-0.0383` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1496` n `87` status `ready` deltaP `-13.6634` edge `-0.0097` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3436` n `87` status `ready` deltaP `-7.22` edge `-0.0535` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4327` n `87` status `ready` deltaP `-23.353` edge `0.0016` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9391` n `87` status `ready` deltaP `-8.6084` edge `-0.0672` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.2473` n `87` status `ready` deltaP `-2.3707` edge `-0.0516` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6914` n `87` status `ready` deltaP `-11.8229` edge `-0.1391` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.9053` n `87` status `ready` deltaP `-20.5967` edge `-0.3888` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-18.8561` n `69` status `ready` deltaP `-26.1776` edge `-0.3795` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
