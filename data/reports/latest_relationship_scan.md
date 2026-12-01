# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T03:52:32.394772+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8012`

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

- `market_context_high->equity_24h` score `1.1263` n `92` status `ready` deltaP `11.0884` edge `0.0396` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.9345` n `92` status `ready` deltaP `21.6787` edge `0.0257` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.3584` n `92` status `ready` deltaP `8.4843` edge `0.026` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3335` n `116` status `ready` deltaP `10.5307` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3011` n `114` status `ready` deltaP `5.4129` edge `-0.0037` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.469` n `114` status `ready` deltaP `11.3982` edge `0.341` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.5278` n `116` status `ready` deltaP `-2.2455` edge `-0.0015` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5843` n `116` status `ready` deltaP `-2.0958` edge `-0.0048` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.812` n `116` status `ready` deltaP `-5.0227` edge `-0.0079` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-0.8401` n `114` status `ready` deltaP `1.2998` edge `0.0873` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-0.9013` n `116` status `ready` deltaP `-1.0789` edge `-0.0153` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-1.0385` n `92` status `ready` deltaP `7.2841` edge `-0.002` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5779` n `116` status `ready` deltaP `-5.2447` edge `0.0315` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6033` n `114` status `ready` deltaP `-13.6152` edge `0.0198` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6297` n `114` status `ready` deltaP `-6.71` edge `0.0106` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9492` n `114` status `ready` deltaP `-7.8198` edge `-0.0171` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6715` n `116` status `ready` deltaP `-7.6864` edge `-0.0349` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2889` n `92` status `ready` deltaP `-6.9746` edge `-0.1937` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.234` n `114` status `ready` deltaP `-1.6047` edge `0.0108` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.7124` n `92` status `ready` deltaP `-15.6401` edge `-0.2518` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
