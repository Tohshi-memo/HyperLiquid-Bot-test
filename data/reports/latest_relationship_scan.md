# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T16:37:30.479409+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.9381` n `53` status `ready` deltaP `59.9294` edge `7.5034` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.2699` n `53` status `ready` deltaP `49.1056` edge `5.8256` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.8638` n `53` status `ready` deltaP `43.2131` edge `1.3011` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0271` n `53` status `ready` deltaP `34.9805` edge `1.1656` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6207` n `53` status `ready` deltaP `31.7419` edge `0.8364` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4337` n `53` status `ready` deltaP `39.5016` edge `0.4065` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8776` n `53` status `ready` deltaP `49.4719` edge `0.1742` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9262` n `53` status `ready` deltaP `41.7655` edge `0.073` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.4977` n `53` status `ready` deltaP `38.1479` edge `0.0414` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0522` n `53` status `ready` deltaP `11.993` edge `0.3028` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.037` n `53` status `ready` deltaP `37.4972` edge `0.0214` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5517` n `53` status `ready` deltaP `5.6745` edge `0.1878` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5206` n `53` status `ready` deltaP `6.4887` edge `0.1422` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4087` n `53` status `ready` deltaP `21.4134` edge `0.0096` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3484` n `53` status `ready` deltaP `17.8624` edge `0.0202` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.0666` n `53` status `ready` deltaP `4.1775` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2096` n `53` status `ready` deltaP `1.8727` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2268` n `53` status `ready` deltaP `0.3446` edge `0.0365` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6205` n `53` status `ready` deltaP `-4.717` edge `-0.0018` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1476` n `53` status `ready` deltaP `-2.9921` edge `0.012` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
