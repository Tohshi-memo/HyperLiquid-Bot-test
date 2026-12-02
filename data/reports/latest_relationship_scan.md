# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T01:37:29.576417+00:00`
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

- `market_context_high->unknown_4h` score `178.4062` n `116` status `ready` deltaP `0.5625` edge `14.8701` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.1274` n `116` status `ready` deltaP `29.7594` edge `0.2379` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3631` n `116` status `ready` deltaP `10.9798` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1655` n `116` status `ready` deltaP `7.6167` edge `-0.001` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2646` n `116` status `ready` deltaP `17.4869` edge `0.0292` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6194` n `116` status `ready` deltaP `-2.3952` edge `-0.0073` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6906` n `116` status `ready` deltaP `-4.7904` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.83` n `116` status `ready` deltaP `-4.873` edge `-0.0112` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9458` n `116` status `ready` deltaP `9.5931` edge `0.2919` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.2815` n `116` status `ready` deltaP `-2.8795` edge `-0.0349` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3005` n `116` status `ready` deltaP `-3.3244` edge `-0.0515` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.604` n `116` status `ready` deltaP `-12.069` edge `0.0094` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6348` n `116` status `ready` deltaP `-4.9453` edge `0.0222` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0696` n `116` status `ready` deltaP `-12.7996` edge `-0.0052` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3502` n `116` status `ready` deltaP `-10.2975` edge `-0.034` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.3852` n `116` status `ready` deltaP `-3.874` edge `-0.0763` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8167` n `116` status `ready` deltaP `-9.0337` edge `-0.0454` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.9496` n `116` status `ready` deltaP `-7.5431` edge `-0.2623` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.3977` n `116` status `ready` deltaP `-0.1017` edge `-0.5128` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.7988` n `116` status `ready` deltaP `-4.4627` edge `-0.0453` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
