# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T05:22:37.440004+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8658`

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

- `market_context_high->unknown_24h` score `970.0866` n `33` status `ready` deltaP `2.2569` edge `80.8255` maxDD `0.0`
- `market_context_high->unknown_4h` score `187.6541` n `52` status `ready` deltaP `4.3269` edge `15.6195` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.5882` n `33` status `ready` deltaP `39.7569` edge `2.1173` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.6357` n `33` status `ready` deltaP `37.5947` edge `1.1427` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.0116` n `33` status `ready` deltaP `14.9306` edge `0.7314` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1723` n `52` status `ready` deltaP `14.6224` edge `0.2176` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9601` n `33` status `ready` deltaP `22.1118` edge `0.138` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.6435` n `52` status `ready` deltaP `10.0141` edge `0.4787` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.6287` n `33` status `ready` deltaP `32.1812` edge `0.0417` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1662` n `52` status `ready` deltaP `21.0952` edge `0.0605` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1321` n `52` status `ready` deltaP `28.0253` edge `0.022` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7934` n `33` status `ready` deltaP `13.1471` edge `0.1893` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8482` n `52` status `ready` deltaP `8.2911` edge `0.058` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3191` n `52` status `ready` deltaP `1.0019` edge `0.1021` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2787` n `52` status `ready` deltaP `14.1524` edge `0.0011` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2261` n `52` status `ready` deltaP `9.9148` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5904` n `52` status `ready` deltaP `-4.5947` edge `0.0015` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.861` n `52` status `ready` deltaP `-1.2547` edge `0.0067` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2766` n `52` status `ready` deltaP `-3.8462` edge `0.0008` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.9004` n `52` status `ready` deltaP `-14.6361` edge `-0.0033` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
