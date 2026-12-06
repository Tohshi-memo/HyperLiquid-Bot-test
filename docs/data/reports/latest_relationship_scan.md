# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T23:37:27.796035+00:00`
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

- `market_context_high->unknown_4h` score `175.1981` n `33` status `ready` deltaP `4.1159` edge `14.5724` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `89.5493` n `34` status `ready` deltaP `46.5993` edge `7.3932` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.7448` n `34` status `ready` deltaP `53.6765` edge `6.0847` maxDD `-2.7717`
- `market_context_high->crypto_major_24h` score `60.089` n `33` status `ready` deltaP `67.1875` edge `4.5595` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.72` n `33` status `ready` deltaP `62.5` edge `4.06` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1676` n `33` status `ready` deltaP `41.3194` edge `2.2385` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.0307` n `33` status `ready` deltaP `53.8295` edge `1.7321` maxDD `-0.0727`
- `news_risk_high->equity_24h` score `20.4704` n `34` status `ready` deltaP `41.3194` edge `1.4304` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `20.062` n `33` status `ready` deltaP `50.0` edge `1.3385` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.9833` n `53` status `ready` deltaP `34.2183` edge `1.0837` maxDD `-3.3902`
- `market_context_high->commodity_24h` score `11.7415` n `33` status `ready` deltaP `31.2342` edge `0.8389` maxDD `-2.4939`
- `news_risk_high->crypto_alt_4h` score `11.2359` n `53` status `ready` deltaP `31.1321` edge `0.8084` maxDD `-3.0365`
- `market_context_high->equity_4h` score `7.6609` n `33` status `ready` deltaP `38.2992` edge `0.3919` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.7709` n `33` status `ready` deltaP `47.9167` edge `0.2448` maxDD `0.0`
- `news_risk_high->index_24h` score `4.4857` n `34` status `ready` deltaP `39.0932` edge `0.1274` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.4495` n `34` status `ready` deltaP `36.4583` edge `0.0444` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.2725` n `53` status `ready` deltaP `39.6313` edge `0.0268` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `3.2689` n `33` status `ready` deltaP `15.6959` edge `0.3825` maxDD `-2.7775`
- `news_risk_high->commodity_4h` score `3.2017` n `53` status `ready` deltaP `38.2594` edge `0.036` maxDD `-0.2737`
- `market_context_high->crypto_alt_1h` score `2.8749` n `33` status `ready` deltaP `13.4504` edge `0.3267` maxDD `-1.8238`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
