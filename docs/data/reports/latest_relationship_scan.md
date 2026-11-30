# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T08:37:26.567309+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8682`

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

- `market_context_high->equity_24h` score `4.3644` n `71` status `ready` deltaP `16.7792` edge `0.2715` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.6587` n `71` status `ready` deltaP `30.7292` edge `0.0167` maxDD `0.0`
- `market_context_high->index_24h` score `0.8856` n `71` status `ready` deltaP `14.175` edge `0.032` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3103` n `92` status `ready` deltaP `9.5157` edge `0.0004` maxDD `-0.2578`
- `market_context_high->fx_24h` score `0.2238` n `71` status `ready` deltaP `10.3702` edge `-0.0027` maxDD `-0.6861`
- `market_context_high->commodity_1h` score `-0.4119` n `92` status `ready` deltaP `-2.0958` edge `0.0074` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5987` n `92` status `ready` deltaP `-1.5751` edge `-0.008` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6589` n `92` status `ready` deltaP `-4.12` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9027` n `92` status `ready` deltaP `-4.6527` edge `-0.0111` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9287` n `92` status `ready` deltaP `-0.6893` edge `-0.006` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9383` n `71` status `ready` deltaP `4.2375` edge `-0.0438` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5081` n `92` status `ready` deltaP `-15.065` edge `0.0416` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9335` n `92` status `ready` deltaP `-10.3327` edge `-0.0042` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9563` n `92` status `ready` deltaP `-4.1755` edge `-0.0193` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.0605` n `92` status `ready` deltaP `-4.0419` edge `-0.0517` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3353` n `92` status `ready` deltaP `-8.8454` edge `-0.0416` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0589` n `92` status `ready` deltaP `1.8823` edge `0.0724` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5843` n `92` status `ready` deltaP `-13.4991` edge `-0.119` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2088` n `92` status `ready` deltaP `-13.7527` edge `-0.2896` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.7724` n `71` status `ready` deltaP `-25.0146` edge `-0.3252` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
