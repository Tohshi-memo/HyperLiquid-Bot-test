# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T15:22:27.099156+00:00`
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

- `market_context_high->equity_24h` score `6.151` n `80` status `ready` deltaP `17.8125` edge `0.4135` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.1773` n `80` status `ready` deltaP `26.7361` edge `0.0032` maxDD `0.0`
- `market_context_high->index_24h` score `1.2875` n `80` status `ready` deltaP `15.2083` edge `0.0586` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2418` n `92` status `ready` deltaP `8.3181` edge `-0.0004` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4813` n `92` status `ready` deltaP `-2.6946` edge `0.0025` maxDD `-0.366`
- `market_context_high->fx_24h` score `-0.4879` n `80` status `ready` deltaP `5.4514` edge `-0.0103` maxDD `-1.7545`
- `market_context_high->metal_1h` score `-0.5122` n `92` status `ready` deltaP `-0.6769` edge `-0.0029` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.5926` n `92` status `ready` deltaP `-3.3715` edge `-0.0023` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6354` n `92` status `ready` deltaP `-2.0612` edge `0.0059` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-1.0036` n `92` status `ready` deltaP `-2.8036` edge `0.0937` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.0302` n `92` status `ready` deltaP `-1.299` edge `-0.0104` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1694` n `80` status `ready` deltaP `1.6667` edge `-0.0563` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6317` n `92` status `ready` deltaP `-15.5223` edge `0.0288` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.6946` n `92` status `ready` deltaP `-3.5928` edge `-0.0242` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.7695` n `92` status `ready` deltaP `-9.1132` edge `0.0087` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0748` n `92` status `ready` deltaP `-8.2466` edge `-0.0122` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.2948` n `92` status `ready` deltaP `4.3213` edge `0.1541` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.2903` n `92` status `ready` deltaP `-13.05` edge `-0.0975` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6765` n `92` status `ready` deltaP `-12.3807` edge `-0.2305` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.9691` n `80` status `ready` deltaP `-19.9306` edge `-0.1279` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
