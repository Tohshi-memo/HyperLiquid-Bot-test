# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T08:37:40.773472+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6121`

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

- `news_risk_high->crypto_major_24h` score `88.2426` n `53` status `ready` deltaP `53.98` edge `7.2351` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.287` n `53` status `ready` deltaP `56.8396` edge `5.8588` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.9965` n `33` status `ready` deltaP `51.8477` edge `1.8258` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.9822` n `33` status `ready` deltaP `49.2378` edge `1.5036` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.9385` n `53` status `ready` deltaP `37.7424` edge `1.0938` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3556` n `53` status `ready` deltaP `32.2365` edge `1.0446` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.8329` n `53` status `ready` deltaP `30.3699` edge `0.7799` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.8093` n `33` status `ready` deltaP `17.5286` edge `0.4353` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4292` n `33` status `ready` deltaP `18.4631` edge `0.3767` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5849` n `53` status `ready` deltaP `40.5431` edge `0.126` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.7447` n `33` status `ready` deltaP `20.1358` edge `0.2302` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2691` n `53` status `ready` deltaP `39.7837` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1335` n `53` status `ready` deltaP `37.4972` edge `0.0354` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5028` n `53` status `ready` deltaP `10.496` edge `0.267` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.0726` n `53` status `ready` deltaP `21.2231` edge `0.0816` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.0532` n `53` status `ready` deltaP `29.016` edge `-0.0181` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.2849` n `53` status `ready` deltaP `20.3463` edge `0.0064` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2387` n `53` status `ready` deltaP `4.6266` edge `0.1687` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.2332` n `33` status `ready` deltaP `18.5144` edge `0.0105` maxDD `-0.1598`
- `news_risk_high->commodity_1h` score `0.8356` n `53` status `ready` deltaP `12.9223` edge `0.0104` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
