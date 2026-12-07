# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T09:37:30.022699+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.9102` n `53` status `ready` deltaP `53.98` edge `7.2074` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.0854` n `53` status `ready` deltaP `56.8396` edge `5.842` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.8821` n `33` status `ready` deltaP `51.5429` edge `1.8183` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.922` n `33` status `ready` deltaP `49.0854` edge `1.4996` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.0453` n `53` status `ready` deltaP `37.7424` edge `1.1027` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2412` n `53` status `ready` deltaP `31.9317` edge `1.0371` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.7727` n `53` status `ready` deltaP `30.2175` edge `0.7759` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.7613` n `33` status `ready` deltaP `17.3789` edge `0.4323` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3956` n `33` status `ready` deltaP `18.3134` edge `0.3749` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5885` n `53` status `ready` deltaP `40.5431` edge `0.1263` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.6456` n `33` status `ready` deltaP `19.5261` edge `0.226` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2278` n `53` status `ready` deltaP `39.3264` edge `0.0251` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.4549` n `53` status `ready` deltaP `10.3463` edge `0.264` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.0046` n `53` status `ready` deltaP `20.7023` edge `0.0794` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `1.9971` n `53` status `ready` deltaP `28.4951` edge `-0.0193` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.2133` n `53` status `ready` deltaP `19.7365` edge `0.0045` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2051` n `53` status `ready` deltaP `4.4769` edge `0.1669` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.1918` n `33` status `ready` deltaP `18.0571` edge `0.0101` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8536` n `53` status `ready` deltaP `13.072` edge `0.0109` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
