# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T06:37:26.109993+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8922`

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

- `market_context_high->commodity_24h` score `2.9162` n `65` status `ready` deltaP `32.1181` edge `0.0289` maxDD `0.0`
- `market_context_high->equity_24h` score `2.1552` n `65` status `ready` deltaP `15.2191` edge `0.0978` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1125` n `65` status `ready` deltaP `15.8307` edge `0.0089` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.4332` n `65` status `ready` deltaP `12.6149` edge `0.0047` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3025` n `92` status `ready` deltaP `9.366` edge `0.0004` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3909` n `92` status `ready` deltaP `-1.7964` edge `0.0081` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6236` n `92` status `ready` deltaP `-2.0242` edge `-0.0082` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6604` n `92` status `ready` deltaP `-4.12` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9169` n `92` status `ready` deltaP `-4.8051` edge `-0.0119` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9251` n `92` status `ready` deltaP `-0.6893` edge `-0.0057` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.009` n `65` status `ready` deltaP `2.6362` edge `-0.0422` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.4524` n `92` status `ready` deltaP `-14.6076` edge `0.0457` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9201` n `92` status `ready` deltaP `-10.1802` edge `-0.0035` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9359` n `92` status `ready` deltaP `-4.0231` edge `-0.0177` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.1684` n `92` status `ready` deltaP `-4.7904` edge `-0.0557` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3844` n `92` status `ready` deltaP `-9.2945` edge `-0.0449` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.1658` n `92` status `ready` deltaP `0.9676` edge `0.0648` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6082` n `92` status `ready` deltaP `-13.6488` edge `-0.12` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.245` n `92` status `ready` deltaP `-14.21` edge `-0.2912` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.9515` n `65` status `ready` deltaP `-31.3408` edge `-0.5197` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
