# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T10:30:05.753845+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6127`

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

- `news_risk_high->crypto_major_24h` score `87.7074` n `53` status `ready` deltaP `53.98` edge `7.1905` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.9702` n `53` status `ready` deltaP `56.8396` edge `5.8324` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7193` n `33` status `ready` deltaP `50.9331` edge `1.8088` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.7904` n `33` status `ready` deltaP `48.4756` edge `1.4927` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2886` n `53` status `ready` deltaP `38.2632` edge `1.1195` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.0784` n `53` status `ready` deltaP `31.3219` edge `1.0276` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6411` n `53` status `ready` deltaP `29.6077` edge `0.769` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.844` n `33` status `ready` deltaP `17.828` edge `0.4362` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4711` n `33` status `ready` deltaP `18.7625` edge `0.3782` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5969` n `53` status `ready` deltaP `40.5431` edge `0.127` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.5634` n `33` status `ready` deltaP `19.0688` edge `0.2222` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.1974` n `53` status `ready` deltaP `39.0216` edge `0.0246` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1395` n `53` status `ready` deltaP `37.4972` edge `0.0359` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5376` n `53` status `ready` deltaP `10.7954` edge `0.2679` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `1.9959` n `53` status `ready` deltaP `28.4951` edge `-0.0194` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9298` n `53` status `ready` deltaP `20.0078` edge `0.0778` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2806` n `53` status `ready` deltaP `4.926` edge `0.1702` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.1614` n `33` status `ready` deltaP `17.7523` edge `0.0096` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.1528` n `53` status `ready` deltaP `19.2792` edge `0.0025` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8428` n `53` status `ready` deltaP `12.9223` edge `0.011` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
