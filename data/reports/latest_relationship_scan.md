# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T15:37:30.129265+00:00`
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

- `market_context_high->equity_24h` score `2.1048` n `65` status `ready` deltaP `15.2191` edge `0.0936` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.4444` n `65` status `ready` deltaP `13.3707` edge `0.0082` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.4176` n `65` status `ready` deltaP `12.6149` edge `0.0034` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2462` n `87` status `ready` deltaP `7.9204` edge `0.0009` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.2046` n `65` status `ready` deltaP `27.5989` edge `-0.0021` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1208` n `87` status `ready` deltaP `6.4742` edge `0.0065` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3637` n `87` status `ready` deltaP `-1.0238` edge `0.0073` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3831` n `87` status `ready` deltaP `1.1735` edge `-0.0011` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5003` n `87` status `ready` deltaP `3.4834` edge `0.0087` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6781` n `87` status `ready` deltaP `-4.5203` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8803` n `65` status `ready` deltaP `2.6362` edge `-0.0257` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1033` n `87` status `ready` deltaP `-1.6174` edge `-0.0376` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0673` n `87` status `ready` deltaP `-12.2915` edge `-0.0083` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2953` n `87` status `ready` deltaP `-6.7709` edge `-0.0503` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3892` n `87` status `ready` deltaP `-22.5908` edge `0.0021` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7865` n `87` status `ready` deltaP `-8.4559` edge `-0.0555` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-3.9514` n `87` status `ready` deltaP `-1.1512` edge `-0.0218` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5463` n `87` status `ready` deltaP `-10.775` edge `-0.134` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.4471` n `87` status `ready` deltaP `-18.9199` edge `-0.3618` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.4746` n `65` status `ready` deltaP `-30.9936` edge `-0.5656` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
