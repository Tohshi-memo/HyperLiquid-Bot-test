# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T04:22:25.872186+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `92.1079` n `52` status `ready` deltaP `56.6907` edge `7.5204` maxDD `-15.8143`
- `news_risk_high->crypto_alt_24h` score `72.7899` n `52` status `ready` deltaP `44.2308` edge `5.8181` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.0889` n `52` status `ready` deltaP `39.7169` edge `1.1765` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7731` n `52` status `ready` deltaP `34.8499` edge `1.1453` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5948` n `52` status `ready` deltaP `31.9887` edge `0.8326` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4547` n `52` status `ready` deltaP `40.0641` edge `0.4037` maxDD `-0.6322`
- `news_risk_high->index_24h` score `5.4924` n `52` status `ready` deltaP `46.1271` edge `0.1644` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.9659` n `52` status `ready` deltaP `45.82` edge `0.1126` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1937` n `52` status `ready` deltaP `44.5239` edge `0.0769` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8631` n `52` status `ready` deltaP `11.0087` edge `0.2936` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7227` n `52` status `ready` deltaP `33.8532` edge `0.0195` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5054` n `52` status `ready` deltaP `5.3662` edge `0.186` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.435` n `52` status `ready` deltaP `21.8926` edge `0.0086` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3881` n `52` status `ready` deltaP `18.298` edge `0.0206` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1664` n `52` status `ready` deltaP `5.6755` edge `0.1181` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2006` n `52` status `ready` deltaP `5.7923` edge `0.005` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1856` n `52` status `ready` deltaP `1.1746` edge `0.0344` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.3787` n `52` status `ready` deltaP `0.1037` edge `-0.001` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6071` n `52` status `ready` deltaP `-4.445` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.629` n `52` status `ready` deltaP `-10.1496` edge `-0.002` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
