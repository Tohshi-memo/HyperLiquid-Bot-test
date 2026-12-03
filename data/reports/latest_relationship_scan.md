# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T19:52:40.440149+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7366`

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

- `market_context_high->unknown_4h` score `234.5729` n `116` status `ready` deltaP `0.2576` edge `19.5527` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7807` n `116` status `ready` deltaP `37.7455` edge `0.2391` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `2.8663` n `116` status `ready` deltaP `15.2539` edge `1.2831` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.8588` n `116` status `ready` deltaP `8.7524` edge `0.1162` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.0516` n `116` status `ready` deltaP `14.1663` edge `0.5175` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4908` n `116` status `ready` deltaP `13.2253` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1695` n `116` status `ready` deltaP `22.1744` edge `0.0536` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1294` n `116` status `ready` deltaP `12.3423` edge `0.0053` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0574` n `116` status `ready` deltaP `4.4121` edge `0.0185` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4278` n `116` status `ready` deltaP `0.4491` edge `-0.0017` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6813` n `116` status `ready` deltaP `-4.6407` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.871` n `116` status `ready` deltaP `-0.0052` edge `0.0872` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0496` n `116` status `ready` deltaP `-7.867` edge `-0.0194` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1239` n `116` status `ready` deltaP `-5.9714` edge `0.0303` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.3728` n `116` status `ready` deltaP `-4.4858` edge `-0.0533` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.1083` n `116` status `ready` deltaP `-13.4094` edge `-0.0061` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2943` n `116` status `ready` deltaP `-6.6385` edge `0.0056` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4969` n `116` status `ready` deltaP `-4.1789` edge `-0.0891` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2793` n `116` status `ready` deltaP `-18.0719` edge `-0.0596` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8527` n `116` status `ready` deltaP `-1.4667` edge `-0.2114` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
