# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T11:07:27.641302+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.6666` n `53` status `ready` deltaP `53.98` edge `7.1871` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.957` n `53` status `ready` deltaP `56.8396` edge `5.8313` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7027` n `33` status `ready` deltaP `51.0856` edge `1.8064` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.781` n `33` status `ready` deltaP `48.628` edge `1.4909` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4591` n `53` status `ready` deltaP `38.6104` edge `1.1314` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0618` n `53` status `ready` deltaP `31.4744` edge `1.0252` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6317` n `53` status `ready` deltaP `29.7601` edge `0.7672` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8464` n `33` status `ready` deltaP `17.828` edge `0.4364` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4807` n `33` status `ready` deltaP `18.7625` edge `0.379` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.6053` n `53` status `ready` deltaP `40.5431` edge `0.1277` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.63` n `33` status `ready` deltaP `19.5261` edge `0.2247` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.1682` n `53` status `ready` deltaP `38.7167` edge `0.0242` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1443` n `53` status `ready` deltaP `37.4972` edge `0.0363` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.54` n `53` status `ready` deltaP `10.7954` edge `0.2681` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.0297` n `53` status `ready` deltaP `28.8424` edge `-0.0189` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9214` n `53` status `ready` deltaP `20.0078` edge `0.0771` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2902` n `53` status `ready` deltaP `4.926` edge `0.171` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1444` n `53` status `ready` deltaP `19.2792` edge `0.0018` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.1322` n `33` status `ready` deltaP `17.4474` edge `0.0092` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8416` n `53` status `ready` deltaP `12.9223` edge `0.0109` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
