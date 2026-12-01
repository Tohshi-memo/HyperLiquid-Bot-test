# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T22:37:33.897755+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7708`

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

- `market_context_high->unknown_4h` score `164.7656` n `116` status `ready` deltaP `0.41` edge `13.7344` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9914` n `113` status `ready` deltaP `29.4847` edge `0.2284` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3304` n `116` status `ready` deltaP `10.381` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1782` n `116` status `ready` deltaP `7.3118` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2883` n `113` status `ready` deltaP `17.2105` edge `0.028` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.2455` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6338` n `116` status `ready` deltaP `-3.8922` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8712` n `116` status `ready` deltaP `-5.4718` edge `-0.0125` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9802` n `116` status `ready` deltaP `9.5931` edge `0.2875` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1867` n `116` status `ready` deltaP `-2.4262` edge `-0.0429` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.1962` n `113` status `ready` deltaP `-2.1126` edge `-0.0329` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5134` n `116` status `ready` deltaP `-11.0019` edge `0.0139` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5647` n `116` status `ready` deltaP `-4.3465` edge `0.0272` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9977` n `116` status `ready` deltaP `-11.7325` edge `-0.0031` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3221` n `116` status `ready` deltaP `-3.874` edge `-0.0682` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4206` n `116` status `ready` deltaP `-10.9073` edge `-0.0358` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7987` n `116` status `ready` deltaP `-8.7343` edge `-0.0451` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.0922` n `113` status `ready` deltaP `-8.3656` edge `-0.2687` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.1558` n `113` status `ready` deltaP `0.4916` edge `-0.4966` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.0139` n `116` status `ready` deltaP `-5.2249` edge `-0.0678` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
