# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T23:52:27.845041+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.0822` n `53` status `ready` deltaP `57.105` edge `7.4509` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.961` n `53` status `ready` deltaP `44.3396` edge `5.7483` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.7216` n `53` status `ready` deltaP `39.1313` edge `1.1498` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3828` n `53` status `ready` deltaP `33.1512` edge `1.1241` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1491` n `53` status `ready` deltaP `29.9126` edge `0.8093` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4961` n `53` status `ready` deltaP `40.1467` edge `0.4074` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.5491` n `53` status `ready` deltaP `46.4459` edge `0.167` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.4104` n `53` status `ready` deltaP `42.7313` edge `0.0869` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9686` n `53` status `ready` deltaP `42.0703` edge `0.0745` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8775` n `53` status `ready` deltaP `35.6679` edge `0.0203` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8339` n `53` status `ready` deltaP `11.2445` edge `0.2896` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4521` n `53` status `ready` deltaP `5.6745` edge `0.1795` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3149` n `53` status `ready` deltaP `17.563` edge `0.0194` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3095` n `53` status `ready` deltaP `20.8036` edge `0.0054` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0707` n `53` status `ready` deltaP `4.6595` edge `0.1169` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1517` n `53` status `ready` deltaP `5.2254` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2347` n `53` status `ready` deltaP `1.5733` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3143` n `53` status `ready` deltaP `0.1949` edge `0.0302` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6127` n `53` status `ready` deltaP `-4.5673` edge `-0.0018` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.466` n `53` status `ready` deltaP `-7.7503` edge `0.0029` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
