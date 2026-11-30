# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T06:07:31.821436+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8908`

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

- `market_context_high->commodity_24h` score `3.0016` n `65` status `ready` deltaP `32.4653` edge `0.0337` maxDD `0.0`
- `market_context_high->equity_24h` score `2.0748` n `65` status `ready` deltaP `15.2191` edge `0.0911` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1185` n `65` status `ready` deltaP `15.8307` edge `0.0094` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.42` n `65` status `ready` deltaP `12.6149` edge `0.0036` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3025` n `92` status `ready` deltaP `9.366` edge `0.0004` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3785` n `92` status `ready` deltaP `-1.6467` edge `0.0087` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6166` n `92` status `ready` deltaP `-1.8745` edge `-0.0083` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6511` n `92` status `ready` deltaP `-3.9703` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9074` n `92` status `ready` deltaP `-4.6527` edge `-0.0117` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9263` n `92` status `ready` deltaP `-0.6893` edge `-0.0058` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9808` n `65` status `ready` deltaP `2.9835` edge `-0.0409` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.424` n `92` status `ready` deltaP `-14.3028` edge `0.0473` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9178` n `92` status `ready` deltaP `-10.1802` edge `-0.0032` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9226` n `92` status `ready` deltaP `-4.0231` edge `-0.016` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.142` n `92` status `ready` deltaP `-4.6407` edge `-0.0545` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3961` n `92` status `ready` deltaP `-9.4442` edge `-0.0454` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.1492` n `92` status `ready` deltaP `1.1201` edge `0.0659` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6142` n `92` status `ready` deltaP `-13.6488` edge `-0.1205` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2419` n `92` status `ready` deltaP `-14.21` edge `-0.2908` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.868` n `65` status `ready` deltaP `-31.1672` edge `-0.5139` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
