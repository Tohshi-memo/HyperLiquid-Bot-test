# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T10:22:23.877521+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.753` n `53` status `ready` deltaP `53.98` edge `7.1943` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.9954` n `53` status `ready` deltaP `56.8396` edge `5.8345` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7459` n `33` status `ready` deltaP `51.0856` edge `1.81` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.8134` n `33` status `ready` deltaP `48.628` edge `1.4936` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2195` n `53` status `ready` deltaP `38.0896` edge `1.1149` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.105` n `53` status `ready` deltaP `31.4744` edge `1.0288` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.6641` n `53` status `ready` deltaP `29.7601` edge `0.7699` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8368` n `33` status `ready` deltaP `17.828` edge `0.4356` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4651` n `33` status `ready` deltaP `18.7625` edge `0.3777` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5945` n `53` status `ready` deltaP `40.5431` edge `0.1268` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.5562` n `33` status `ready` deltaP `19.0688` edge `0.2216` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2108` n `53` status `ready` deltaP `39.174` edge `0.0247` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1383` n `53` status `ready` deltaP `37.4972` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5304` n `53` status `ready` deltaP `10.7954` edge `0.2673` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `1.9971` n `53` status `ready` deltaP `28.4951` edge `-0.0193` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9473` n `53` status `ready` deltaP `20.1814` edge `0.0781` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2746` n `53` status `ready` deltaP `4.926` edge `0.1697` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.1748` n `33` status `ready` deltaP `17.9047` edge `0.0097` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.1588` n `53` status `ready` deltaP `19.2792` edge `0.003` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.856` n `53` status `ready` deltaP `13.072` edge `0.0111` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
