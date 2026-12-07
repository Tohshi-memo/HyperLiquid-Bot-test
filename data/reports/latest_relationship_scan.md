# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T17:22:27.454418+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `89.1123` n `53` status `ready` deltaP `55.7161` edge `7.296` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.3178` n `53` status `ready` deltaP `58.0549` edge `5.9366` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.2543` n `33` status `ready` deltaP `51.6953` edge `1.8483` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.147` n `33` status `ready` deltaP `49.5427` edge `1.5153` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6096` n `53` status `ready` deltaP `42.9507` edge `1.365` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6134` n `53` status `ready` deltaP `32.0841` edge `1.0671` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9977` n `53` status `ready` deltaP `30.6748` edge `0.7916` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0622` n `33` status `ready` deltaP `19.0256` edge `0.4464` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5886` n `33` status `ready` deltaP `19.3613` edge `0.384` maxDD `-1.7884`
- `news_risk_high->index_24h` score `5.1021` n `53` status `ready` deltaP `44.1889` edge `0.1448` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.8296` n `33` status `ready` deltaP `23.0322` edge `0.3013` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2161` n `53` status `ready` deltaP `38.2594` edge `0.0372` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9942` n `53` status `ready` deltaP `36.8874` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7558` n `53` status `ready` deltaP `11.993` edge `0.2781` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.6926` n `53` status `ready` deltaP `23.8273` edge `0.1159` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.5331` n `53` status `ready` deltaP `32.3146` edge `-0.0001` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.5872` n `53` status `ready` deltaP `3.1351` edge `0.1701` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3981` n `53` status `ready` deltaP `5.5248` edge `0.176` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2763` n `53` status `ready` deltaP `20.1939` edge `0.0067` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9583` n `33` status `ready` deltaP `15.6181` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
