# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T10:07:29.809971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8918`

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

- `market_context_high->equity_24h` score `2.3264` n `49` status `ready` deltaP `16.6596` edge `0.0963` maxDD `-0.0795`
- `market_context_high->metal_24h` score `0.6765` n `49` status `ready` deltaP `15.3557` edge `-0.0079` maxDD `-0.3808`
- `market_context_high->fx_1h` score `0.6272` n `80` status `ready` deltaP `10.9506` edge `0.0014` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.1837` n `49` status `ready` deltaP `27.9018` edge `-0.0068` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1095` n `72` status `ready` deltaP `6.1822` edge `0.0075` maxDD `-0.1673`
- `market_context_high->fx_24h` score `0.0889` n `49` status `ready` deltaP `8.1385` edge `-0.0025` maxDD `-0.8958`
- `market_context_high->index_24h` score `-0.0585` n `49` status `ready` deltaP `6.9338` edge `0.0016` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.1833` n `80` status `ready` deltaP `2.1482` edge `-0.0003` maxDD `-0.3351`
- `market_context_high->commodity_1h` score `-0.3615` n `80` status `ready` deltaP `-2.0509` edge `0.0061` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4547` n `72` status `ready` deltaP `3.7094` edge `0.0096` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.7159` n `80` status `ready` deltaP `-5.2994` edge `-0.0057` maxDD `-0.3932`
- `market_context_high->equity_1h` score `-0.7424` n `80` status `ready` deltaP `1.759` edge `-0.0344` maxDD `-3.1342`
- `market_context_high->commodity_4h` score `-2.1331` n `72` status `ready` deltaP `-17.8015` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.2254` n `80` status `ready` deltaP `-7.2006` edge `-0.0568` maxDD `-11.7741`
- `market_context_high->equity_4h` score `-3.5173` n `72` status `ready` deltaP `-16.9377` edge `-0.1403` maxDD `-6.4844`
- `market_context_high->index_4h` score `-4.0821` n `72` status `ready` deltaP `-21.731` edge `-0.0205` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.1151` n `80` status `ready` deltaP `-10.509` edge `-0.1252` maxDD `-14.8131`
- `market_context_high->crypto_major_4h` score `-8.5939` n `72` status `ready` deltaP `-7.8083` edge `-0.2136` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.577` n `72` status `ready` deltaP `-28.4891` edge `-0.5915` maxDD `-49.6657`
- `market_context_high->crypto_major_24h` score `-21.3031` n `49` status `ready` deltaP `-35.7143` edge `-0.727` maxDD `-50.8133`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
