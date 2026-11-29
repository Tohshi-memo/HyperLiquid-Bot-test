# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T21:52:37.330241+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9068`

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

- `market_context_high->commodity_24h` score `2.802` n `67` status `ready` deltaP `31.7371` edge `0.0605` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.4421` n `67` status `ready` deltaP `15.7702` edge `0.0347` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7609` n `67` status `ready` deltaP `16.6797` edge `0.013` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4101` n `67` status `ready` deltaP `13.166` edge `-0.0009` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3304` n `82` status `ready` deltaP `9.5845` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0167` n `82` status `ready` deltaP `5.4878` edge `0.0044` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3559` n `82` status `ready` deltaP `-1.0479` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3901` n `82` status `ready` deltaP `0.9201` edge `-0.0003` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6901` n `82` status `ready` deltaP `-4.7064` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8939` n `67` status `ready` deltaP `4.0397` edge `-0.0368` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.0326` n `82` status `ready` deltaP `-1.2195` edge `-0.0043` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.287` n `82` status `ready` deltaP `-4.6407` edge `-0.041` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1689` n `82` status `ready` deltaP `-23.933` edge `0.016` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.381` n `82` status `ready` deltaP `-17.378` edge `-0.0146` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.9292` n `82` status `ready` deltaP `-11.8902` edge `-0.0926` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-4.0135` n `82` status `ready` deltaP `-10.3549` edge `-0.0666` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.6172` n `82` status `ready` deltaP `-5.9451` edge `-0.0752` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0655` n `82` status `ready` deltaP `-14.9993` edge `-0.1491` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.5016` n `82` status `ready` deltaP `-23.4756` edge `-0.4193` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.5206` n `67` status `ready` deltaP `-28.5137` edge `-0.4193` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
