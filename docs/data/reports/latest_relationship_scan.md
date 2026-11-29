# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T09:52:32.227886+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10024`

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

- `market_context_high->equity_24h` score `2.3677` n `48` status `ready` deltaP `14.4097` edge `0.1203` maxDD `-0.1909`
- `market_context_high->metal_24h` score `0.8964` n `48` status `ready` deltaP `16.8403` edge `-0.0048` maxDD `-0.2882`
- `market_context_high->fx_1h` score `0.5988` n `79` status `ready` deltaP `10.6098` edge `0.0013` maxDD `-0.1042`
- `market_context_high->commodity_24h` score `0.1585` n `48` status `ready` deltaP `27.7778` edge `-0.0092` maxDD `-10.1198`
- `market_context_high->fx_4h` score `0.1217` n `72` status `ready` deltaP `6.3346` edge `0.0075` maxDD `-0.1673`
- `market_context_high->fx_24h` score `0.028` n `48` status `ready` deltaP `7.1181` edge `-0.0035` maxDD `-0.8958`
- `market_context_high->index_24h` score `-0.0801` n `48` status `ready` deltaP `6.4236` edge `0.0032` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.1188` n `79` status `ready` deltaP `2.6472` edge `0.0001` maxDD `-0.3049`
- `market_context_high->commodity_1h` score `-0.2969` n `79` status `ready` deltaP `-1.4496` edge `0.0062` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.4571` n `72` status `ready` deltaP `3.7094` edge `0.0094` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.691` n `79` status `ready` deltaP `-4.8795` edge `-0.0056` maxDD `-0.3705`
- `market_context_high->equity_1h` score `-0.8662` n `79` status `ready` deltaP `-0.5779` edge `-0.0342` maxDD `-3.1728`
- `market_context_high->commodity_4h` score `-2.1339` n `72` status `ready` deltaP `-17.8015` edge `0.0029` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.1546` n `79` status `ready` deltaP `-6.8123` edge `-0.0542` maxDD `-11.4628`
- `market_context_high->equity_4h` score `-3.5758` n `72` status `ready` deltaP `-16.4804` edge `-0.1449` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0967` n `72` status `ready` deltaP `-21.8834` edge `-0.0207` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.0282` n `79` status `ready` deltaP `-10.2157` edge `-0.124` maxDD `-14.4864`
- `market_context_high->crypto_major_4h` score `-8.6215` n `72` status `ready` deltaP `-7.8083` edge `-0.2159` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.4243` n `72` status `ready` deltaP `-28.1673` edge `-0.5881` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-20.8185` n `48` status `ready` deltaP `-35.5903` edge `-0.713` maxDD `-49.1016`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
