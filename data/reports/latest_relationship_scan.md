# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T12:37:26.391767+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8064`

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

- `market_context_high->unknown_4h` score `42.0696` n `116` status `ready` deltaP `0.7149` edge `3.5077` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.7551` n `92` status `ready` deltaP `27.0607` edge `0.0582` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3756` n `116` status `ready` deltaP `11.2792` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2264` n `116` status `ready` deltaP `6.5496` edge `-0.0017` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5664` n `116` status `ready` deltaP `-1.7964` edge `-0.0045` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.6077` n `92` status `ready` deltaP `2.4079` edge `-0.014` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.6306` n `116` status `ready` deltaP `-3.8922` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7979` n `92` status `ready` deltaP `10.7564` edge `0.0057` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9008` n `116` status `ready` deltaP `-6.2203` edge `-0.0113` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9727` n `116` status `ready` deltaP `9.1358` edge `0.2915` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.143` n `116` status `ready` deltaP `-2.7256` edge `-0.0353` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.409` n `116` status `ready` deltaP `-11.1544` edge `0.0283` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6504` n `116` status `ready` deltaP `-5.5441` edge `0.0242` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-1.7012` n `116` status `ready` deltaP `-1.1301` edge `-0.0069` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.8095` n `116` status `ready` deltaP `-8.6838` edge `0.0007` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3518` n `116` status `ready` deltaP `-10.6024` edge `-0.0321` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.804` n `116` status `ready` deltaP `-8.7343` edge `-0.0449` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.7943` n `92` status `ready` deltaP `-9.058` edge `-0.2446` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-4.6098` n `92` status `ready` deltaP `5.0121` edge `-0.3979` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8172` n `116` status `ready` deltaP `-3.7005` edge `-0.05` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
