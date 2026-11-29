# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T21:07:28.022591+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9056`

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

- `market_context_high->commodity_24h` score `2.8896` n `67` status `ready` deltaP `31.7371` edge `0.0678` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.1577` n `67` status `ready` deltaP `15.7702` edge `0.011` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7927` n `67` status `ready` deltaP `17.2005` edge `0.0136` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.3837` n `67` status `ready` deltaP `13.166` edge `-0.0031` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3281` n `82` status `ready` deltaP `9.5845` edge `0.0003` maxDD `-0.1042`
- `market_context_high->fx_4h` score `-0.0271` n `82` status `ready` deltaP `5.0305` edge `0.0038` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3473` n `82` status `ready` deltaP `-0.8982` edge `0.0077` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.401` n `82` status `ready` deltaP `0.7704` edge `-0.0007` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6995` n `82` status `ready` deltaP `-4.8561` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.937` n `67` status `ready` deltaP `3.6924` edge `-0.04` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.075` n `82` status `ready` deltaP `-1.5244` edge `-0.0058` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.3034` n `82` status `ready` deltaP `-4.6407` edge `-0.0431` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1414` n `82` status `ready` deltaP `-23.6281` edge `0.0175` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.4094` n `82` status `ready` deltaP `-17.8353` edge `-0.0152` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.9795` n `82` status `ready` deltaP `-12.3476` edge `-0.096` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-4.0603` n `82` status `ready` deltaP `-10.3549` edge `-0.0705` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.6469` n `82` status `ready` deltaP `-5.9451` edge `-0.079` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.1027` n `82` status `ready` deltaP `-14.9993` edge `-0.1522` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.5376` n `82` status `ready` deltaP `-23.4756` edge `-0.4223` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.5638` n `67` status `ready` deltaP `-28.5137` edge `-0.4229` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
