# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T18:07:28.157921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9046`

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

- `market_context_high->equity_24h` score `3.7059` n `68` status `ready` deltaP `16.0335` edge `0.2216` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6268` n `68` status `ready` deltaP `13.4293` edge `0.0154` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4686` n `68` status `ready` deltaP `13.7765` edge `0.0086` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0843` n `87` status `ready` deltaP `6.0169` edge `0.0065` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `-0.0076` n `68` status `ready` deltaP `26.3378` edge `-0.0209` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.3831` n `87` status `ready` deltaP `1.1735` edge `-0.0011` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3886` n `87` status `ready` deltaP `-1.4729` edge `0.0071` maxDD `-0.4347`
- `market_context_high->index_1h` score `-0.64` n `87` status `ready` deltaP `-3.7718` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6487` n `87` status `ready` deltaP `1.959` edge `0.0065` maxDD `-0.5561`
- `market_context_high->metal_24h` score `-0.6993` n `68` status `ready` deltaP `4.1973` edge `-0.0129` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.0986` n `87` status `ready` deltaP `-1.4677` edge `-0.038` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1409` n `87` status `ready` deltaP `-13.511` edge `-0.0096` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3373` n `87` status `ready` deltaP `-7.22` edge `-0.0527` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.4232` n `87` status `ready` deltaP `-23.2005` edge `0.0018` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9137` n `87` status `ready` deltaP `-8.4559` edge `-0.0661` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.2332` n `87` status `ready` deltaP `-2.3707` edge `-0.0498` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6686` n `87` status `ready` deltaP `-11.6732` edge `-0.1382` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.8703` n `87` status `ready` deltaP `-20.4443` edge `-0.3869` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.4377` n `68` status `ready` deltaP `-27.3285` edge `-0.4203` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
