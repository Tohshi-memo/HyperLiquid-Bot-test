# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T13:37:31.832008+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7376`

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

- `market_context_high->unknown_4h` score `246.7402` n `116` status `ready` deltaP `0.5625` edge `20.5646` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.7903` n `116` status `ready` deltaP `37.7455` edge `0.2399` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.4714` n `116` status `ready` deltaP `14.3187` edge `0.5703` maxDD `-24.836`
- `market_context_high->equity_24h` score `1.223` n `116` status `ready` deltaP `8.2316` edge `0.0667` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->crypto_major_24h` score `0.3135` n `116` status `ready` deltaP `11.0872` edge `0.9836` maxDD `-63.3858`
- `market_context_high->fx_4h` score `0.1777` n `116` status `ready` deltaP `13.2569` edge `0.0054` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.15` n `116` status `ready` deltaP `22.1744` edge `0.0511` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.103` n `116` status `ready` deltaP `4.4121` edge `0.0147` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4613` n `116` status `ready` deltaP `-0.1497` edge `-0.002` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6625` n `116` status `ready` deltaP `-4.491` edge `-0.0038` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.8365` n `116` status `ready` deltaP `-1.0531` edge `0.0986` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0146` n `116` status `ready` deltaP `-7.2682` edge `-0.0189` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1248` n `116` status `ready` deltaP `-6.1239` edge `0.0312` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.1944` n `116` status `ready` deltaP `-3.1747` edge `-0.0389` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0042` n `116` status `ready` deltaP `-3.4167` edge `-0.0305` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.025` n `116` status `ready` deltaP `-12.6472` edge `-0.0005` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.3176` n `116` status `ready` deltaP `-7.6864` edge `0.0096` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1506` n `116` status `ready` deltaP `-16.8524` edge `-0.057` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-4.9221` n `116` status `ready` deltaP `-0.6518` edge `0.1699` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
