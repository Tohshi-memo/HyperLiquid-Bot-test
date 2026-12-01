# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T03:22:28.540249+00:00`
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

- `market_context_high->equity_24h` score `1.4505` n `92` status `ready` deltaP `11.4357` edge `0.0643` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.8767` n `92` status `ready` deltaP `21.3315` edge `0.0232` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.4162` n `92` status `ready` deltaP `8.8315` edge `0.0285` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3413` n `116` status `ready` deltaP `10.6804` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3011` n `114` status `ready` deltaP `5.4129` edge `-0.0037` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.4526` n `114` status `ready` deltaP `11.3982` edge `0.3431` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.545` n `116` status `ready` deltaP `-2.5449` edge `-0.0017` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5625` n `116` status `ready` deltaP `-1.7964` edge `-0.004` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.7941` n `116` status `ready` deltaP `-4.7233` edge `-0.0076` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-0.8236` n `114` status `ready` deltaP `1.4522` edge `0.0884` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-0.9356` n `116` status `ready` deltaP `-1.3783` edge `-0.0177` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-1.0667` n `92` status `ready` deltaP `6.9369` edge `-0.0033` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.5981` n `116` status `ready` deltaP `-5.2447` edge `0.0289` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5986` n `114` status `ready` deltaP `-13.6152` edge `0.0204` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6194` n `114` status `ready` deltaP `-6.5576` edge `0.0109` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9298` n `114` status `ready` deltaP `-7.6674` edge `-0.0165` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7012` n `116` status `ready` deltaP `-7.8361` edge `-0.0377` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2772` n `92` status `ready` deltaP `-6.9746` edge `-0.1922` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2269` n `114` status `ready` deltaP `-1.6047` edge `0.0117` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.5992` n `92` status `ready` deltaP `-15.2929` edge `-0.2396` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
