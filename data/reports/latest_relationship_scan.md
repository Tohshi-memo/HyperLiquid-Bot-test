# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T21:37:33.491326+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8368`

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

- `market_context_high->unknown_4h` score `21.9022` n `93` status `ready` deltaP `1.508` edge `1.8218` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.8842` n `80` status `ready` deltaP `30.3819` edge `0.0378` maxDD `0.0`
- `market_context_high->equity_24h` score `2.5338` n `80` status `ready` deltaP `13.4722` edge `0.141` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6619` n `80` status `ready` deltaP `10.8681` edge `0.0354` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2809` n `105` status `ready` deltaP `7.8372` edge `-0.0005` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0906` n `80` status `ready` deltaP `9.7917` edge `0.0117` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.581` n `105` status `ready` deltaP `-2.2726` edge `-0.0032` maxDD `-1.1581`
- `market_context_high->metal_4h` score `-0.679` n `93` status `ready` deltaP `-2.7046` edge `0.0046` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.7035` n `105` status `ready` deltaP `-5.2794` edge `-0.0038` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.817` n `105` status `ready` deltaP `-5.5917` edge `-0.0062` maxDD `-0.9014`
- `market_context_high->fx_4h` score `-1.0228` n `93` status `ready` deltaP `-0.8753` edge `-0.0084` maxDD `-1.3462`
- `market_context_high->equity_4h` score `-1.3348` n `93` status `ready` deltaP `-3.9077` edge `0.0586` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4284` n `80` status `ready` deltaP `1.6667` edge `-0.0895` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5379` n `93` status `ready` deltaP `-14.6768` edge `0.0352` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.8387` n `105` status `ready` deltaP `-4.3142` edge `-0.0314` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.8554` n `93` status `ready` deltaP `-10.4953` edge `0.0069` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2685` n `105` status `ready` deltaP `-9.7961` edge `-0.0267` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.643` n `93` status `ready` deltaP `3.3848` edge `0.1157` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2807` n `105` status `ready` deltaP `-13.3191` edge `-0.0949` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0458` n `93` status `ready` deltaP `-13.1687` edge `-0.2726` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
