# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T06:37:40.252948+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.1133` n `109` status `ready` deltaP `8.5691` edge `0.0329` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7483` n `123` status `ready` deltaP `-4.7709` edge `-0.0086` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.9095` n `123` status `ready` deltaP `2.0326` edge `-0.0184` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2317` n `123` status `ready` deltaP `-2.2674` edge `-0.0059` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2898` n `123` status `ready` deltaP `3.3028` edge `0.0008` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5709` n `123` status `ready` deltaP `-12.1952` edge `-0.0124` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9097` n `123` status `ready` deltaP `-11.5744` edge `-0.0114` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3057` n `123` status `ready` deltaP `-4.1666` edge `-0.0219` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.8881` n `109` status `ready` deltaP `-4.1571` edge `-0.1131` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3854` n `123` status `ready` deltaP `-9.0502` edge `-0.1261` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5574` n `109` status `ready` deltaP `-14.4209` edge `-0.0482` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9169` n `123` status `ready` deltaP `-15.2439` edge `-0.1389` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0302` n `109` status `ready` deltaP `-2.7619` edge `-0.0149` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0577` n `123` status `ready` deltaP `-17.7559` edge `-0.1077` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.5126` n `123` status `ready` deltaP `-11.7241` edge `-0.1556` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.3908` n `123` status `ready` deltaP `-4.2175` edge `-0.2364` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.4082` n `123` status `ready` deltaP `-1.8293` edge `-0.2633` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.5547` n `109` status `ready` deltaP `-18.4378` edge `-0.5552` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.7538` n `109` status `ready` deltaP `-26.072` edge `-1.5913` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
