# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T06:22:26.974292+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7964`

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

- `market_context_high->commodity_24h` score `1.2378` n `92` status `ready` deltaP `23.4148` edge `0.0394` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3429` n `116` status `ready` deltaP `10.6804` edge `0.0011` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.0707` n `92` status `ready` deltaP `6.7482` edge `0.0136` maxDD `-0.2158`
- `market_context_high->fx_4h` score `-0.2319` n `116` status `ready` deltaP `6.5496` edge `-0.0024` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.4928` n `116` status `ready` deltaP `-1.6467` edge `-0.001` maxDD `-0.4295`
- `market_context_high->equity_24h` score `-0.497` n `92` status `ready` deltaP `9.3523` edge `-0.0841` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `-0.5843` n `116` status `ready` deltaP `10.9651` edge `0.3291` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6054` n `116` status `ready` deltaP `-2.3952` edge `-0.0055` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.8265` n `116` status `ready` deltaP `-0.3304` edge `-0.0107` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-0.8369` n `116` status `ready` deltaP `-5.3221` edge `-0.0091` maxDD `-1.0176`
- `market_context_high->fx_24h` score `-0.9116` n `92` status `ready` deltaP `9.0203` edge `0.0027` maxDD `-5.0429`
- `market_context_high->equity_4h` score `-1.0366` n `116` status `ready` deltaP `0.8516` edge `0.0651` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-1.5054` n `116` status `ready` deltaP `-4.3465` edge `0.0348` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.5209` n `116` status `ready` deltaP `-12.5263` edge `0.0231` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.6631` n `116` status `ready` deltaP `-7.0069` edge `0.0083` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.0225` n `116` status `ready` deltaP `-8.3158` edge `-0.0199` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.5593` n `116` status `ready` deltaP `-6.6385` edge `-0.0275` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.3677` n `92` status `ready` deltaP `-6.9746` edge `-0.2038` maxDD `-7.5166`
- `market_context_high->crypto_alt_4h` score `-6.2741` n `116` status `ready` deltaP `-1.5664` edge `0.0054` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-11.4564` n `92` status `ready` deltaP `-17.3763` edge `-0.3356` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
