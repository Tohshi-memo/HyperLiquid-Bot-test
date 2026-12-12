# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T21:52:30.077901+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9851`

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

- `market_context_high->unknown_24h` score `935.1882` n `33` status `ready` deltaP `2.2569` edge `77.9173` maxDD `0.0`
- `market_context_high->unknown_4h` score `167.8434` n `52` status `ready` deltaP `4.4793` edge `13.9676` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.3461` n `33` status `ready` deltaP `40.4514` edge `2.0925` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.7609` n `33` status `ready` deltaP `34.9905` edge `0.9205` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `4.0193` n `33` status `ready` deltaP `14.757` edge `0.4832` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1875` n `52` status `ready` deltaP `15.2322` edge `0.2148` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0771` n `33` status `ready` deltaP `37.2159` edge `0.0455` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.6212` n `33` status `ready` deltaP `18.6395` edge `0.1329` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3481` n `52` status `ready` deltaP `9.4044` edge `0.4449` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.1053` n `52` status `ready` deltaP `27.7204` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0651` n `52` status `ready` deltaP `19.8757` edge `0.0602` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.6882` n `33` status `ready` deltaP `12.2791` edge `0.1816` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8722` n `52` status `ready` deltaP `8.1414` edge `0.061` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3455` n `52` status `ready` deltaP `1.7504` edge `0.1005` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.246` n `52` status `ready` deltaP `13.5536` edge `0.0009` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2027` n `52` status `ready` deltaP `9.4657` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5507` n `52` status `ready` deltaP `-3.8462` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7928` n `52` status `ready` deltaP `-0.4925` edge `0.0073` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3298` n `52` status `ready` deltaP `-4.1511` edge `-0.0016` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8093` n `52` status `ready` deltaP `-13.5882` edge `-0.0027` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
