# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T10:07:26.070146+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.801` n `53` status `ready` deltaP `53.98` edge `7.1983` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.023` n `53` status `ready` deltaP `56.8396` edge `5.8368` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.7905` n `33` status `ready` deltaP `51.238` edge `1.8127` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.8544` n `33` status `ready` deltaP `48.7805` edge `1.496` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.1552` n `53` status `ready` deltaP `37.916` edge `1.1107` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1496` n `53` status `ready` deltaP `31.6268` edge `1.0315` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.7051` n `53` status `ready` deltaP `29.9126` edge `0.7723` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8164` n `33` status `ready` deltaP `17.6783` edge `0.4349` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.446` n `33` status `ready` deltaP `18.6128` edge `0.3771` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5933` n `53` status `ready` deltaP `40.5431` edge `0.1267` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.5864` n `33` status `ready` deltaP `19.2212` edge `0.2231` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2132` n `53` status `ready` deltaP `39.174` edge `0.0249` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1371` n `53` status `ready` deltaP `37.4972` edge `0.0357` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.51` n `53` status `ready` deltaP `10.6457` edge `0.2666` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `1.9983` n `53` status `ready` deltaP `28.4951` edge `-0.0192` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `1.9648` n `53` status `ready` deltaP `20.3551` edge `0.0784` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.2555` n `53` status `ready` deltaP `4.7763` edge `0.1691` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.1794` n `53` status `ready` deltaP `19.4317` edge `0.0037` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.1772` n `33` status `ready` deltaP `17.9047` edge `0.0099` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8572` n `53` status `ready` deltaP `13.072` edge `0.0112` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
