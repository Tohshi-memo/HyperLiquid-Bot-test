# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T03:07:32.270779+00:00`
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

- `market_context_high->equity_24h` score `1.6228` n `92` status `ready` deltaP `11.6093` edge `0.0775` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.8496` n `92` status `ready` deltaP `21.1579` edge `0.0221` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.4468` n `92` status `ready` deltaP `9.0051` edge `0.0299` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3335` n `116` status `ready` deltaP `10.5307` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3011` n `114` status `ready` deltaP `5.4129` edge `-0.0037` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `-0.455` n `114` status `ready` deltaP `11.3982` edge `0.3428` maxDD `-24.836`
- `market_context_high->index_1h` score `-0.5458` n `116` status `ready` deltaP `-2.5449` edge `-0.0018` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5516` n `116` status `ready` deltaP `-1.6467` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.784` n `116` status `ready` deltaP `-4.5736` edge `-0.0073` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-0.8244` n `114` status `ready` deltaP `1.4522` edge `0.0883` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-0.9387` n `116` status `ready` deltaP `-1.3783` edge `-0.0181` maxDD `-3.7783`
- `market_context_high->fx_24h` score `-1.0804` n `92` status `ready` deltaP `6.7633` edge `-0.0039` maxDD `-5.0429`
- `market_context_high->commodity_4h` score `-1.5868` n `114` status `ready` deltaP `-13.4628` edge `0.0209` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6083` n `116` status `ready` deltaP `-5.2447` edge `0.0276` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6186` n `114` status `ready` deltaP `-6.5576` edge `0.011` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.9286` n `114` status `ready` deltaP `-7.6674` edge `-0.0164` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.709` n `116` status `ready` deltaP `-7.8361` edge `-0.0387` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2725` n `92` status `ready` deltaP `-6.9746` edge `-0.1916` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.234` n `114` status `ready` deltaP `-1.6047` edge `0.0108` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.5473` n `92` status `ready` deltaP `-15.1193` edge `-0.2341` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
