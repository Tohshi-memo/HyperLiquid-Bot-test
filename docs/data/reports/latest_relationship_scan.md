# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T02:52:23.277804+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6322`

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

- `market_context_high->unknown_4h` score `402.3407` n `103` status `ready` deltaP `1.8693` edge `33.5226` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `13.1853` n `103` status `ready` deltaP `22.5206` edge `2.2595` maxDD `-43.8703`
- `market_context_high->equity_24h` score `10.6462` n `103` status `ready` deltaP `21.2901` edge `0.7649` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.9649` n `103` status `ready` deltaP `40.9537` edge `0.3164` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `5.8928` n `103` status `ready` deltaP `22.9428` edge `0.9578` maxDD `-18.4212`
- `market_context_high->index_24h` score `3.2768` n `103` status `ready` deltaP `25.0` edge `0.1064` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `0.9313` n `103` status `ready` deltaP `10.9075` edge `0.627` maxDD `-35.0918`
- `market_context_high->fx_1h` score `0.4034` n `103` status `ready` deltaP `11.7682` edge `0.0016` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.0771` n `103` status `ready` deltaP `3.6378` edge `0.1671` maxDD `-11.8508`
- `market_context_high->equity_4h` score `-0.1504` n `103` status `ready` deltaP `2.4036` edge `0.1508` maxDD `-5.5551`
- `market_context_high->fx_24h` score `-0.3066` n `103` status `ready` deltaP `14.7148` edge `0.0423` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.3268` n `103` status `ready` deltaP `1.9868` edge `0.001` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.5098` n `103` status `ready` deltaP `4.3364` edge `-0.0004` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.6573` n `103` status `ready` deltaP `-4.9721` edge `0.0` maxDD `-0.423`
- `market_context_high->equity_1h` score `-0.9278` n `103` status `ready` deltaP `-2.6626` edge `-0.0084` maxDD `-3.7569`
- `market_context_high->crypto_alt_1h` score `-1.0023` n `103` status `ready` deltaP `-1.2165` edge `0.1025` maxDD `-14.1644`
- `market_context_high->metal_1h` score `-1.086` n `103` status `ready` deltaP `-9.2277` edge `-0.0152` maxDD `-1.0013`
- `market_context_high->commodity_4h` score `-1.1049` n `103` status `ready` deltaP `-2.3399` edge `0.0456` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.3901` n `103` status `ready` deltaP `-8.5248` edge `0.0214` maxDD `-0.7557`
- `market_context_high->metal_4h` score `-1.7412` n `103` status `ready` deltaP `-14.0451` edge `-0.0364` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
