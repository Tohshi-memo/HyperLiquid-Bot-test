# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T14:37:29.627410+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8316`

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

- `market_context_high->equity_24h` score `6.5071` n `80` status `ready` deltaP `18.3333` edge `0.4397` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.1852` n `80` status `ready` deltaP `26.9097` edge `0.0027` maxDD `0.0`
- `market_context_high->index_24h` score `1.3568` n `80` status `ready` deltaP `15.7292` edge `0.0609` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4478` n `92` status `ready` deltaP `-2.3952` edge `0.0048` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.4935` n `92` status `ready` deltaP `-0.3775` edge `-0.0025` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.5306` n `80` status `ready` deltaP `4.9306` edge `-0.0123` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.5856` n `92` status `ready` deltaP `-3.2218` edge `-0.0024` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6362` n `92` status `ready` deltaP `-2.0612` edge `0.0058` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-0.9643` n `92` status `ready` deltaP `-2.4987` edge `0.0967` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.029` n `92` status `ready` deltaP `-1.299` edge `-0.0103` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1499` n `80` status `ready` deltaP `1.6667` edge `-0.0538` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6184` n `92` status `ready` deltaP `-15.3698` edge `0.0295` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.6574` n `92` status `ready` deltaP `-3.5928` edge `-0.0211` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.7615` n `92` status `ready` deltaP `-8.9607` edge `0.0087` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0413` n `92` status `ready` deltaP `-7.9472` edge `-0.0099` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.2363` n `92` status `ready` deltaP `4.3213` edge `0.1616` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2496` n `92` status `ready` deltaP `-12.9003` edge `-0.0951` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6398` n `92` status `ready` deltaP `-12.3807` edge `-0.2258` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.771` n `80` status `ready` deltaP `-19.9306` edge `-0.1025` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
