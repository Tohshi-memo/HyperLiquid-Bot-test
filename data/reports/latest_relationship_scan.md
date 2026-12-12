# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T05:22:27.595937+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9675`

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

- `market_context_high->unknown_24h` score `745.3967` n `33` status `ready` deltaP `2.0833` edge `62.1025` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.5223` n `33` status `ready` deltaP `2.0002` edge `30.7907` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `70.0472` n `46` status `ready` deltaP `50.6944` edge `5.4993` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7285` n `46` status `ready` deltaP `3.9573` edge `4.7997` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2133` n `46` status `ready` deltaP `36.1111` edge `3.9437` maxDD `0.0`
- `market_context_high->equity_24h` score `28.3024` n `33` status `ready` deltaP `43.0556` edge `2.0715` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3714` n `33` status `ready` deltaP `43.0248` edge `1.1052` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.8922` n `46` status `ready` deltaP `36.5339` edge `1.098` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.6116` n `46` status `ready` deltaP `33.868` edge `0.8641` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.5653` n `46` status `ready` deltaP `58.9372` edge `0.3251` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2298` n `33` status `ready` deltaP `33.0808` edge `0.4723` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.6437` n `46` status `ready` deltaP `42.1498` edge `0.4049` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.8287` n `46` status `ready` deltaP `26.1268` edge `0.4745` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3467` n `46` status `ready` deltaP `42.7914` edge `0.1651` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.2364` n `33` status `ready` deltaP `23.6235` edge `0.3296` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0509` n `46` status `ready` deltaP `52.7372` edge `0.0821` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9723` n `33` status `ready` deltaP `10.0073` edge `0.2112` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.9054` n `33` status `ready` deltaP `20.7229` edge `0.1427` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5365` n `46` status `ready` deltaP `31.8863` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.342` n `46` status `ready` deltaP `10.2708` edge `0.2551` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
