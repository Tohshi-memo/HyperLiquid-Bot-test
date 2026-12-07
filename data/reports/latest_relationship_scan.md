# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T07:52:26.106910+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `7343`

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

- `news_risk_high->crypto_major_24h` score `88.5114` n `53` status `ready` deltaP `53.98` edge `7.2575` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.4658` n `53` status `ready` deltaP `56.8396` edge `5.8737` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.1913` n `30` status `ready` deltaP `52.0021` edge `1.841` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1988` n `30` status `ready` deltaP `49.6951` edge `1.5186` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.8677` n `53` status `ready` deltaP `37.7424` edge `1.0879` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.511` n `53` status `ready` deltaP `32.6939` edge `1.0545` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9451` n `53` status `ready` deltaP `30.8272` edge `0.7862` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8572` n `33` status `ready` deltaP `17.828` edge `0.4373` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4544` n `33` status `ready` deltaP `18.6128` edge `0.3778` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5825` n `53` status `ready` deltaP `40.5431` edge `0.1258` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.027` n `30` status `ready` deltaP `21.0467` edge `0.2434` maxDD `-1.8504`
- `news_risk_high->fx_4h` score `3.2947` n `53` status `ready` deltaP `40.0886` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5508` n `53` status `ready` deltaP `10.7954` edge `0.269` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.1299` n `53` status `ready` deltaP `21.7439` edge `0.0829` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.1105` n `53` status `ready` deltaP `29.5368` edge `-0.0168` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3347` n `53` status `ready` deltaP `20.8036` edge `0.0075` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.2965` n `30` status `ready` deltaP `18.5162` edge `0.0114` maxDD `-0.144`
- `news_risk_high->crypto_alt_1h` score `1.2639` n `53` status `ready` deltaP `4.7763` edge `0.1698` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8236` n `53` status `ready` deltaP `12.7726` edge `0.0104` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
