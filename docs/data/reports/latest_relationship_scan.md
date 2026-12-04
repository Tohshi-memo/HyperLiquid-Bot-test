# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T18:22:32.256971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6810`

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

- `market_context_high->unknown_4h` score `303.4331` n `116` status `ready` deltaP `1.6296` edge `25.2819` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.8239` n `116` status `ready` deltaP `37.7455` edge `0.2427` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.6171` n `116` status `ready` deltaP `15.7747` edge `1.5041` maxDD `-63.3858`
- `market_context_high->equity_24h` score `4.6021` n `116` status `ready` deltaP `12.3983` edge `0.3205` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.8565` n `116` status `ready` deltaP `16.9102` edge `0.6024` maxDD `-24.836`
- `market_context_high->index_24h` score `1.0757` n `116` status `ready` deltaP `13.2663` edge `0.0539` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4207` n `116` status `ready` deltaP `12.0277` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0378` n `116` status `ready` deltaP `19.223` edge `0.0467` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1325` n `116` status `ready` deltaP `7.9216` edge `0.0012` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.3461` n `116` status `ready` deltaP `1.7964` edge `-0.0002` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6096` n `116` status `ready` deltaP `-3.8922` edge `-0.001` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6457` n `116` status `ready` deltaP `1.9409` edge `0.1031` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-0.8176` n `116` status `ready` deltaP `-1.5507` edge `0.0401` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.981` n `116` status `ready` deltaP `-7.2682` edge `-0.0146` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.0173` n `116` status `ready` deltaP `-2.9888` edge `-0.0177` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-1.0992` n `116` status `ready` deltaP `-1.435` edge `0.0718` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8846` n `116` status `ready` deltaP `-11.7325` edge `0.0114` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0325` n `116` status `ready` deltaP `-3.9439` edge `0.0212` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8118` n `116` status `ready` deltaP `-15.6329` edge `-0.0369` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6024` n `116` status `ready` deltaP `3.0472` edge `-0.1373` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
