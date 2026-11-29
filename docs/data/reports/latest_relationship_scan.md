# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T16:07:27.441532+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8991`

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

- `market_context_high->equity_24h` score `2.3412` n `65` status `ready` deltaP `15.2191` edge `0.1133` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.4368` n `65` status `ready` deltaP `12.6149` edge `0.005` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4346` n `65` status `ready` deltaP `13.1971` edge `0.0081` maxDD `-0.8958`
- `market_context_high->fx_1h` score `0.2618` n `87` status `ready` deltaP `8.2198` edge `0.0009` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.1428` n `65` status `ready` deltaP `27.2516` edge `-0.0077` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1208` n `87` status `ready` deltaP `6.4742` edge `0.0065` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3551` n `87` status `ready` deltaP `-0.8741` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3668` n `87` status `ready` deltaP `1.4729` edge `-0.001` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5295` n `87` status `ready` deltaP `3.1785` edge `0.0083` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6625` n `87` status `ready` deltaP `-4.2209` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8593` n `65` status `ready` deltaP `2.6362` edge `-0.023` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1025` n `87` status `ready` deltaP `-1.6174` edge `-0.0375` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0776` n `87` status `ready` deltaP `-12.4439` edge `-0.0086` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2929` n `87` status `ready` deltaP `-6.7709` edge `-0.05` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3884` n `87` status `ready` deltaP `-22.5908` edge `0.0022` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8153` n `87` status `ready` deltaP `-8.4559` edge `-0.0579` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.0172` n `87` status `ready` deltaP `-1.4561` edge `-0.0282` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5439` n `87` status `ready` deltaP `-10.775` edge `-0.1338` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.5459` n `87` status `ready` deltaP `-19.2248` edge `-0.368` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.3258` n `65` status `ready` deltaP `-30.9936` edge `-0.5532` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
