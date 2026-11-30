# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T00:22:24.369797+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8240`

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

- `market_context_high->commodity_24h` score `2.586` n `67` status `ready` deltaP `31.7371` edge `0.0425` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.4417` n `67` status `ready` deltaP `15.7702` edge `0.118` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6426` n `67` status `ready` deltaP `14.9435` edge `0.0094` maxDD `-0.4649`
- `market_context_high->fx_1h` score `0.5921` n `84` status `ready` deltaP `10.5717` edge `0.001` maxDD `-0.1042`
- `market_context_high->index_24h` score `0.5013` n `67` status `ready` deltaP `13.166` edge `0.0067` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0335` n `82` status `ready` deltaP `5.4878` edge `0.0058` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3684` n `84` status `ready` deltaP `-1.0479` edge `0.006` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3752` n `84` status `ready` deltaP `0.8911` edge `0.0018` maxDD `-0.4674`
- `market_context_high->metal_24h` score `-0.8056` n `67` status `ready` deltaP `4.7341` edge `-0.0301` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.896` n `84` status `ready` deltaP `-2.9798` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-1.0266` n `82` status `ready` deltaP `-1.2195` edge `-0.0038` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.0411` n `84` status `ready` deltaP `-2.8514` edge `-0.0214` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1514` n `82` status `ready` deltaP `-23.4757` edge `0.0152` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3256` n `82` status `ready` deltaP `-16.4634` edge `-0.0136` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7652` n `82` status `ready` deltaP `-10.6707` edge `-0.0797` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.3969` n `84` status `ready` deltaP `-8.6327` edge `-0.0267` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.4147` n `82` status `ready` deltaP `-5.3353` edge `-0.0533` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.4819` n `84` status `ready` deltaP `-13.0739` edge `-0.1133` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.202` n `82` status `ready` deltaP `-22.8659` edge `-0.3984` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3258` n `67` status `ready` deltaP `-27.8192` edge `-0.4077` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
