# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T08:22:34.224947+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7674`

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

- `market_context_high->unknown_4h` score `231.9427` n `116` status `ready` deltaP `0.41` edge `19.3325` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `5.1653` n `116` status `ready` deltaP `17.5108` edge `1.5628` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `4.5407` n `116` status `ready` deltaP `37.7455` edge `0.2191` maxDD `-3.3879`
- `market_context_high->equity_24h` score `3.0971` n `116` status `ready` deltaP `10.8358` edge `0.2055` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `1.9482` n `116` status `ready` deltaP `17.3675` edge `0.6111` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.4698` n `116` status `ready` deltaP `12.9259` edge `0.0024` maxDD `-0.2674`
- `market_context_high->index_24h` score `0.4124` n `116` status `ready` deltaP `7.8844` edge `0.0345` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.1445` n `116` status `ready` deltaP `22.1744` edge `0.0504` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.0551` n `116` status `ready` deltaP `11.1228` edge `0.0039` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2986` n `116` status `ready` deltaP `2.5449` edge `0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5605` n `116` status `ready` deltaP `-2.994` edge `-0.0007` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-0.6325` n `116` status `ready` deltaP `2.0906` edge `0.1038` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-0.738` n `116` status `ready` deltaP `-4.1245` edge `-0.0044` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-0.869` n `116` status `ready` deltaP `-2.4653` edge `0.0396` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9175` n `116` status `ready` deltaP `-2.0906` edge `-0.0109` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-0.9918` n `116` status `ready` deltaP `-0.8253` edge `0.0815` maxDD `-6.9193`
- `market_context_high->index_4h` score `-1.8552` n `116` status `ready` deltaP `-11.1228` edge `0.0111` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.0925` n `116` status `ready` deltaP `-4.6924` edge `0.0185` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.1621` n `116` status `ready` deltaP `-12.4317` edge `-0.0041` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.1425` n `116` status `ready` deltaP `0.6166` edge `-0.1661` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
