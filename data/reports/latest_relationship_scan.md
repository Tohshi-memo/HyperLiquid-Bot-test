# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T01:07:44.226597+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7804`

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

- `market_context_high->unknown_4h` score `178.0688` n `116` status `ready` deltaP `0.41` edge `14.843` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0458` n `115` status `ready` deltaP `29.6694` edge `0.2317` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3554` n `116` status `ready` deltaP `10.8301` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1647` n `116` status `ready` deltaP `7.6167` edge `-0.0009` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.279` n `115` status `ready` deltaP `17.2856` edge `0.0287` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5984` n `116` status `ready` deltaP `-2.0958` edge `-0.0066` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6813` n `116` status `ready` deltaP `-4.6407` edge `-0.0052` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8541` n `116` status `ready` deltaP `-5.1724` edge `-0.0123` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9583` n `116` status `ready` deltaP `9.5931` edge `0.2903` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2817` n `116` status `ready` deltaP `-3.1747` edge `-0.0501` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2947` n `115` status `ready` deltaP `-2.9695` edge `-0.0354` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5811` n `116` status `ready` deltaP `-11.7641` edge `0.0103` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6239` n `116` status `ready` deltaP `-4.9453` edge `0.0236` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0514` n `116` status `ready` deltaP `-12.4947` edge `-0.0049` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.372` n `116` status `ready` deltaP `-3.874` edge `-0.0746` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3818` n `116` status `ready` deltaP `-10.6024` edge `-0.0346` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8128` n `116` status `ready` deltaP `-9.0337` edge `-0.0449` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.9564` n `115` status `ready` deltaP `-7.3581` edge `-0.2641` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.4457` n `115` status `ready` deltaP `-0.1917` edge `-0.5162` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8599` n `116` status `ready` deltaP `-4.7676` edge `-0.0511` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
