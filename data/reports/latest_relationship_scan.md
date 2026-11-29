# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T23:37:28.751750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8374`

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

- `market_context_high->commodity_24h` score `2.634` n `67` status `ready` deltaP `31.7371` edge `0.0465` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.2065` n `67` status `ready` deltaP `15.7702` edge `0.0984` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6782` n `67` status `ready` deltaP `15.4644` edge `0.0105` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4833` n `67` status `ready` deltaP `13.166` edge `0.0052` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3382` n `82` status `ready` deltaP `9.7342` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0287` n `82` status `ready` deltaP `5.4878` edge `0.0054` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3636` n `82` status `ready` deltaP `1.2195` edge `0.0011` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3684` n `82` status `ready` deltaP `-1.0479` edge `0.006` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6551` n `82` status `ready` deltaP `-4.1076` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8087` n `67` status `ready` deltaP `4.7341` edge `-0.0305` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9828` n `82` status `ready` deltaP `-0.7622` edge `-0.0032` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2091` n `82` status `ready` deltaP `-3.8922` edge `-0.036` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1822` n `82` status `ready` deltaP `-23.933` edge `0.0143` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3256` n `82` status `ready` deltaP `-16.4634` edge `-0.0136` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8163` n `82` status `ready` deltaP `-11.1281` edge `-0.0832` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.878` n `82` status `ready` deltaP `-9.6064` edge `-0.0603` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.4681` n `82` status `ready` deltaP `-5.7927` edge `-0.0571` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.9504` n `82` status `ready` deltaP `-14.4005` edge `-0.1435` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.2926` n `82` status `ready` deltaP `-23.3232` edge `-0.4029` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.2874` n `67` status `ready` deltaP `-27.8192` edge `-0.4045` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
