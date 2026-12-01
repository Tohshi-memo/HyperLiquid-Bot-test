# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T02:52:25.181249+00:00`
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

- `market_context_high->equity_24h` score `1.8215` n `92` status `ready` deltaP `11.7829` edge `0.0929` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.8166` n `92` status `ready` deltaP `20.9843` edge `0.0205` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.4799` n `92` status `ready` deltaP `9.1787` edge `0.0315` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3335` n `116` status `ready` deltaP `10.5307` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3019` n `114` status `ready` deltaP `5.4129` edge `-0.0038` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.4448` n `114` status `ready` deltaP `11.3982` edge `0.3441` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.5442` n `116` status `ready` deltaP `-2.5449` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5501` n `116` status `ready` deltaP `-1.6467` edge `-0.0034` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.7723` n `116` status `ready` deltaP `-4.4239` edge `-0.0068` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-0.8135` n `114` status `ready` deltaP `1.4522` edge `0.0897` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-0.9185` n `116` status `ready` deltaP `-1.2286` edge `-0.0165` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-1.0949` n `92` status `ready` deltaP `6.5897` edge `-0.0046` maxDD `-5.0429`
- `market_context_high->commodity_4h` score `-1.586` n `114` status `ready` deltaP `-13.4628` edge `0.021` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5919` n `116` status `ready` deltaP `-5.2447` edge `0.0297` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6179` n `114` status `ready` deltaP `-6.5576` edge `0.0111` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9262` n `114` status `ready` deltaP `-7.6674` edge `-0.0162` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6825` n `116` status `ready` deltaP `-7.6864` edge `-0.0363` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2655` n `92` status `ready` deltaP `-6.9746` edge `-0.1907` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2277` n `114` status `ready` deltaP `-1.6047` edge `0.0116` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.4759` n `92` status `ready` deltaP `-14.9457` edge `-0.2261` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
