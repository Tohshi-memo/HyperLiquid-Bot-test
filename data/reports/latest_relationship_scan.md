# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T08:22:32.758824+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7978`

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

- `market_context_high->commodity_24h` score `1.3998` n `92` status `ready` deltaP `24.6301` edge `0.0448` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3164` n `116` status `ready` deltaP `10.2313` edge `0.0007` maxDD `-0.2674`
- `market_context_high->index_24h` score `-0.1472` n `92` status `ready` deltaP `5.3593` edge `0.0047` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2288` n `116` status `ready` deltaP `6.5496` edge `-0.002` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5208` n `116` status `ready` deltaP `-2.0958` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.5945` n `116` status `ready` deltaP `-2.2455` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.653` n `116` status `ready` deltaP `10.9651` edge `0.3203` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.8222` n `92` status `ready` deltaP `10.4091` edge `0.0049` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.8876` n `116` status `ready` deltaP `-6.0706` edge `-0.0106` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-0.8897` n `116` status `ready` deltaP `-0.7795` edge `-0.0158` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.1637` n `116` status `ready` deltaP `0.8516` edge `0.0488` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5248` n `116` status `ready` deltaP `-12.5263` edge `0.0226` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.56` n `116` status `ready` deltaP `-4.9453` edge `0.0318` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.6818` n `116` status `ready` deltaP `-7.0069` edge `0.0059` maxDD `-0.984`
- `market_context_high->equity_24h` score `-1.7457` n `92` status `ready` deltaP `7.9634` edge `-0.1789` maxDD `-0.2397`
- `market_context_high->metal_4h` score `-2.1692` n `116` status `ready` deltaP `-9.5353` edge `-0.024` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.6256` n `116` status `ready` deltaP `-7.2373` edge `-0.032` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.4566` n `92` status `ready` deltaP `-6.9746` edge `-0.2152` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.4012` n `116` status `ready` deltaP `-1.5664` edge `-0.0109` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-12.0449` n `92` status `ready` deltaP `-18.7651` edge `-0.4018` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
