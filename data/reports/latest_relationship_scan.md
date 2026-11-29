# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T15:52:25.491871+00:00`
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

- `market_context_high->equity_24h` score `2.2344` n `65` status `ready` deltaP `15.2191` edge `0.1044` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.4444` n `65` status `ready` deltaP `13.3707` edge `0.0082` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.4284` n `65` status `ready` deltaP `12.6149` edge `0.0043` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.254` n `87` status `ready` deltaP `8.0701` edge `0.0009` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.1745` n `65` status `ready` deltaP `27.4252` edge `-0.0048` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1208` n `87` status `ready` deltaP `6.4742` edge `0.0065` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3559` n `87` status `ready` deltaP `-0.8741` edge `0.0073` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3746` n `87` status `ready` deltaP `1.3232` edge `-0.001` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.5149` n `87` status `ready` deltaP `3.3309` edge `0.0085` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6703` n `87` status `ready` deltaP `-4.3706` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8686` n `65` status `ready` deltaP `2.6362` edge `-0.0242` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.1111` n `87` status `ready` deltaP `-1.7671` edge `-0.0376` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0768` n `87` status `ready` deltaP `-12.4439` edge `-0.0085` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2937` n `87` status `ready` deltaP `-6.7709` edge `-0.0501` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3884` n `87` status `ready` deltaP `-22.5908` edge `0.0022` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.8045` n `87` status `ready` deltaP `-8.4559` edge `-0.057` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-3.9851` n `87` status `ready` deltaP `-1.3036` edge `-0.0251` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5427` n `87` status `ready` deltaP `-10.775` edge `-0.1337` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.4977` n `87` status `ready` deltaP `-19.0724` edge `-0.365` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.3906` n `65` status `ready` deltaP `-30.9936` edge `-0.5586` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
