# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T02:22:30.954615+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->equity_24h` score `2.2213` n `92` status `ready` deltaP `12.1301` edge `0.1239` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.754` n `92` status `ready` deltaP `20.6371` edge `0.0176` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.5461` n `92` status `ready` deltaP `9.5259` edge `0.0347` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3413` n `116` status `ready` deltaP `10.6804` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3514` n `112` status `ready` deltaP `4.5514` edge `-0.0044` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5247` n `116` status `ready` deltaP `-2.2455` edge `-0.0011` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5477` n `116` status `ready` deltaP `-1.6467` edge `-0.0031` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6876` n `112` status `ready` deltaP `10.5836` edge `0.3184` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.7466` n `116` status `ready` deltaP `-4.1245` edge `-0.0055` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8639` n `116` status `ready` deltaP `-0.9292` edge `-0.0115` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-0.9546` n `112` status `ready` deltaP `0.9582` edge `0.0749` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.1231` n `92` status `ready` deltaP `6.2425` edge `-0.0059` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5178` n `116` status `ready` deltaP `-4.9453` edge `0.0372` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6414` n `112` status `ready` deltaP `-14.4381` edge `0.0204` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6688` n `112` status `ready` deltaP `-7.2082` edge `0.0089` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9163` n `112` status `ready` deltaP `-7.6873` edge `-0.0153` maxDD `-2.118`
- `market_context_high->crypto_alt_1h` score `-2.6076` n `116` status `ready` deltaP `-7.387` edge `-0.0287` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2507` n `92` status `ready` deltaP `-6.9746` edge `-0.1888` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.5552` n `112` status `ready` deltaP `-2.5915` edge `-0.0238` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.3237` n `92` status `ready` deltaP `-14.5985` edge `-0.2089` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
