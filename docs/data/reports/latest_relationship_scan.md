# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T20:22:27.425410+00:00`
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

- `market_context_high->unknown_4h` score `237.6821` n `116` status `ready` deltaP `0.2576` edge `19.8118` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7783` n `116` status `ready` deltaP `37.7455` edge `0.2389` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `3.0765` n `116` status `ready` deltaP `15.4275` edge `1.3089` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9224` n `116` status `ready` deltaP `8.7524` edge `0.1215` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.1117` n `116` status `ready` deltaP `14.1663` edge `0.5252` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4986` n `116` status `ready` deltaP `13.375` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1702` n `116` status `ready` deltaP `22.1744` edge `0.0537` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1468` n `116` status `ready` deltaP `12.6472` edge `0.0055` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0526` n `116` status `ready` deltaP `4.4121` edge `0.0189` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.427` n `116` status `ready` deltaP `0.4491` edge `-0.0016` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6813` n `116` status `ready` deltaP `-4.6407` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8546` n `116` status `ready` deltaP `0.1445` edge `0.0883` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0309` n `116` status `ready` deltaP `-7.5676` edge `-0.019` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1136` n `116` status `ready` deltaP `-5.819` edge `0.0306` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.3635` n `116` status `ready` deltaP `-4.3361` edge `-0.0531` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.1075` n `116` status `ready` deltaP `-13.4094` edge `-0.006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.2756` n `116` status `ready` deltaP `-6.4888` edge `0.007` maxDD `-16.7721`
- `market_context_high->equity_4h` score `-2.4876` n `116` status `ready` deltaP `-4.1789` edge `-0.0879` maxDD `-6.9193`
- `market_context_high->metal_4h` score `-3.2769` n `116` status `ready` deltaP `-18.0719` edge `-0.0594` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8335` n `116` status `ready` deltaP `-1.4667` edge `-0.2098` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
