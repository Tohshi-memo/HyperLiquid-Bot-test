# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T01:52:29.823439+00:00`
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

- `market_context_high->equity_24h` score `2.5922` n `92` status `ready` deltaP `12.4773` edge `0.1525` maxDD `-0.2397`
- `market_context_high->unknown_4h` score `0.794` n `110` status `ready` deltaP `1.5355` edge `0.0626` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `0.6866` n `92` status `ready` deltaP `20.2898` edge `0.0143` maxDD `-3.3879`
- `market_context_high->index_24h` score `0.6087` n `92` status `ready` deltaP `9.8732` edge `0.0376` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3176` n `114` status `ready` deltaP `10.2689` edge `0.0006` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3851` n `110` status `ready` deltaP `3.9634` edge `-0.0048` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5602` n `114` status `ready` deltaP `-2.8233` edge `-0.0018` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7287` n `114` status `ready` deltaP `-4.0656` edge `-0.0036` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8487` n `114` status `ready` deltaP `-1.6467` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.8547` n `110` status `ready` deltaP `9.8919` edge `0.3016` maxDD `-24.836`
- `market_context_high->equity_1h` score `-0.915` n `114` status `ready` deltaP `-1.4313` edge `-0.0147` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.0348` n `110` status `ready` deltaP `0.4352` edge `0.0681` maxDD `-6.9605`
- `market_context_high->fx_24h` score `-1.1505` n `92` status `ready` deltaP `5.8953` edge `-0.0071` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-1.6165` n `114` status `ready` deltaP `-5.5836` edge `0.0288` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6477` n `110` status `ready` deltaP `-14.5455` edge `0.0203` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.7336` n `110` status `ready` deltaP `-8.1984` edge `0.0072` maxDD `-0.984`
- `market_context_high->metal_4h` score `-1.7692` n `110` status `ready` deltaP `-6.9568` edge `-0.0118` maxDD `-1.807`
- `market_context_high->crypto_alt_1h` score `-2.7313` n `114` status `ready` deltaP `-8.1311` edge `-0.0396` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.2382` n `92` status `ready` deltaP `-6.9746` edge `-0.1872` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.8002` n `110` status `ready` deltaP `-3.6142` edge `-0.0484` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
