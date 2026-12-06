# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T23:52:28.181730+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5851`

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

- `news_risk_high->crypto_major_24h` score `90.074` n `35` status `ready` deltaP `47.1875` edge `7.433` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.6989` n `35` status `ready` deltaP `53.9286` edge `6.0792` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.3518` n `32` status `ready` deltaP `67.1875` edge `4.5814` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.912` n `32` status `ready` deltaP `62.5` edge `4.076` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1508` n `32` status `ready` deltaP `41.3194` edge `2.2371` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.1769` n `32` status `ready` deltaP `53.8872` edge `1.7439` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.5196` n `35` status `ready` deltaP `41.3194` edge `1.4345` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `20.373` n `32` status `ready` deltaP `50.1524` edge `1.3634` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.0303` n `53` status `ready` deltaP `34.3707` edge `1.0866` maxDD `-3.3902`
- `market_context_high->unknown_4h` score `12.6989` n `32` status `ready` deltaP `4.1159` edge `1.0308` maxDD `0.0`
- `market_context_high->commodity_24h` score `12.4082` n `32` status `ready` deltaP `33.5069` edge `0.8718` maxDD `-2.2265`
- `news_risk_high->crypto_alt_4h` score `11.2601` n `53` status `ready` deltaP `31.2845` edge `0.8094` maxDD `-3.0365`
- `market_context_high->equity_4h` score `7.5884` n `32` status `ready` deltaP `38.2622` edge `0.3861` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7517` n `32` status `ready` deltaP `47.9167` edge `0.2432` maxDD `0.0`
- `news_risk_high->index_24h` score `4.5526` n `35` status `ready` deltaP `39.3453` edge `0.1313` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.4632` n `35` status `ready` deltaP `36.2847` edge `0.0467` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2725` n `53` status `ready` deltaP `39.6313` edge `0.0268` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `3.2267` n `32` status `ready` deltaP `14.4648` edge `0.3853` maxDD `-2.7775`
- `news_risk_high->commodity_4h` score `3.2223` n `53` status `ready` deltaP `38.4118` edge `0.0367` maxDD `-0.2737`
- `market_context_high->crypto_alt_1h` score `3.0287` n `32` status `ready` deltaP `15.1946` edge `0.3348` maxDD `-1.8238`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
