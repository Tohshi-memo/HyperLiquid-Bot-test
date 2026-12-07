# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T09:22:26.761484+00:00`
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

- `news_risk_high->crypto_major_24h` score `87.9762` n `53` status `ready` deltaP `53.98` edge `7.2129` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.119` n `53` status `ready` deltaP `56.8396` edge `5.8448` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.9183` n `33` status `ready` deltaP `51.6953` edge `1.8203` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.945` n `33` status `ready` deltaP `49.2378` edge `1.5005` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.0105` n `53` status `ready` deltaP `37.7424` edge `1.0998` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2774` n `53` status `ready` deltaP `32.0841` edge `1.0391` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.7957` n `53` status `ready` deltaP `30.3699` edge `0.7768` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.7421` n `33` status `ready` deltaP `17.2292` edge `0.4317` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.374` n `33` status `ready` deltaP `18.1637` edge `0.3741` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5873` n `53` status `ready` deltaP `40.5431` edge `0.1262` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.6769` n `33` status `ready` deltaP `19.6785` edge `0.2276` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2424` n `53` status `ready` deltaP `39.4789` edge `0.0253` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1335` n `53` status `ready` deltaP `37.4972` edge `0.0354` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.4357` n `53` status `ready` deltaP `10.1966` edge `0.2634` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.0106` n `53` status `ready` deltaP `20.7023` edge `0.0799` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `1.9995` n `53` status `ready` deltaP `28.4951` edge `-0.0191` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.2339` n `53` status `ready` deltaP `19.889` edge `0.0052` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.2064` n `33` status `ready` deltaP `18.2096` edge `0.0103` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.1835` n `53` status `ready` deltaP `4.3272` edge `0.1661` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.85` n `53` status `ready` deltaP `13.072` edge `0.0106` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
