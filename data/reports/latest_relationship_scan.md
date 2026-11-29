# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T17:07:56.310654+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8978`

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

- `market_context_high->equity_24h` score `2.7312` n `65` status `ready` deltaP `15.2191` edge `0.1458` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.468` n `65` status `ready` deltaP `12.6149` edge `0.0076` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.3946` n `65` status `ready` deltaP `12.5027` edge `0.0076` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.254` n `87` status `ready` deltaP `8.0701` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1074` n `87` status `ready` deltaP `6.3218` edge `0.0064` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `0.017` n `65` status `ready` deltaP `26.5572` edge `-0.0192` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.3668` n `87` status `ready` deltaP `1.4729` edge `-0.001` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3715` n `87` status `ready` deltaP `-1.1735` edge `0.0073` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.5903` n `87` status `ready` deltaP `2.5687` edge `0.0073` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6641` n `87` status `ready` deltaP `-4.2209` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8203` n `65` status `ready` deltaP `2.6362` edge `-0.018` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1056` n `87` status `ready` deltaP `-1.6174` edge `-0.0379` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1148` n `87` status `ready` deltaP `-13.0536` edge `-0.0093` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.3342` n `87` status `ready` deltaP `-7.22` edge `-0.0523` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3963` n `87` status `ready` deltaP `-22.7432` edge `0.0022` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8789` n `87` status `ready` deltaP `-8.4559` edge `-0.0632` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.1799` n `87` status `ready` deltaP `-2.0658` edge `-0.045` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6158` n `87` status `ready` deltaP `-11.3738` edge `-0.1358` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.7603` n `87` status `ready` deltaP `-19.8346` edge `-0.3818` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.1626` n `65` status `ready` deltaP `-30.9936` edge `-0.5396` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
