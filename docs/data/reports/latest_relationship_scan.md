# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T14:52:25.901172+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `88.3348` n `53` status `ready` deltaP `54.8481` edge `7.237` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.5596` n `53` status `ready` deltaP `57.1868` edge `5.8792` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.1555` n `33` status `ready` deltaP `51.3904` edge `1.8421` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.0854` n `33` status `ready` deltaP `49.2378` edge `1.5122` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.1807` n `53` status `ready` deltaP `41.2146` edge `1.2575` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5146` n `53` status `ready` deltaP `31.7792` edge `1.0609` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9361` n `53` status `ready` deltaP `30.3699` edge `0.7885` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0491` n `33` status `ready` deltaP `18.7262` edge `0.4473` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5563` n `33` status `ready` deltaP `19.2116` edge `0.3823` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.86` n `53` status `ready` deltaP `42.4528` edge `0.1362` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.4429` n `33` status `ready` deltaP `21.8127` edge `0.2772` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2449` n `53` status `ready` deltaP `38.2594` edge `0.0396` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0186` n `53` status `ready` deltaP `37.1923` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7426` n `53` status `ready` deltaP `11.6936` edge `0.279` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.3796` n `53` status `ready` deltaP `31.4465` edge `-0.0071` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `2.2537` n `53` status `ready` deltaP `22.0912` edge `0.0909` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3658` n `53` status `ready` deltaP `5.3751` edge `0.1743` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2339` n `53` status `ready` deltaP `19.889` edge `0.0052` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.2004` n `53` status `ready` deltaP `1.9156` edge `0.146` maxDD `-1.3657`
- `market_context_high->fx_4h` score `0.9827` n `33` status `ready` deltaP `15.923` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
