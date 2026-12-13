# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T01:52:29.913743+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9872`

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

- `market_context_high->unknown_24h` score `932.8638` n `33` status `ready` deltaP `2.2569` edge `77.7236` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.129` n `52` status `ready` deltaP `4.4793` edge `15.4914` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.6454` n `33` status `ready` deltaP `40.2778` edge `2.1186` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.3662` n `33` status `ready` deltaP `36.7266` edge `1.0427` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `5.8704` n `33` status `ready` deltaP `14.9306` edge `0.6363` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.4031` n `52` status `ready` deltaP `15.8419` edge `0.2287` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.8495` n `33` status `ready` deltaP `34.6118` edge `0.0439` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.8449` n `33` status `ready` deltaP `20.8965` edge `0.1365` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.7725` n `52` status `ready` deltaP `10.4714` edge `0.4922` maxDD `-10.5245`
- `market_context_high->metal_4h` score `2.1419` n `52` status `ready` deltaP `20.7903` edge `0.0605` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0565` n `52` status `ready` deltaP `27.1107` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7841` n `33` status `ready` deltaP `13.1471` edge `0.1881` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8937` n `52` status `ready` deltaP `8.4408` edge `0.0608` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3689` n `52` status `ready` deltaP `1.7504` edge `0.1035` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2545` n `52` status `ready` deltaP `13.7033` edge `0.001` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2097` n `52` status `ready` deltaP `9.6154` edge `0.0019` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5741` n `52` status `ready` deltaP `-4.2953` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7818` n `52` status `ready` deltaP `-0.3401` edge `0.0072` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.1665` n `52` status `ready` deltaP `-3.084` edge `0.0049` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8764` n `52` status `ready` deltaP `-14.3367` edge `-0.0033` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
