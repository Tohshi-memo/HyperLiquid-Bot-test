# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T15:22:37.411020+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8577` n `53` status `ready` deltaP `59.9294` edge `7.4967` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.4658` n `53` status `ready` deltaP `49.7989` edge `5.8373` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.2984` n `53` status `ready` deltaP `43.9063` edge `1.3327` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.7853` n `53` status `ready` deltaP `34.5231` edge `1.1485` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4775` n `53` status `ready` deltaP `31.437` edge `0.8265` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3513` n `53` status `ready` deltaP `38.9817` edge `0.4031` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9251` n `53` status `ready` deltaP `49.9918` edge `0.1747` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.937` n `53` status `ready` deltaP `41.7655` edge `0.0739` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.3492` n `53` status `ready` deltaP `37.2813` edge `0.0348` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0394` n `53` status `ready` deltaP `37.4972` edge `0.0216` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `3.021` n `53` status `ready` deltaP `11.993` edge `0.3002` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5145` n `53` status `ready` deltaP `5.5248` edge `0.1857` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3352` n `53` status `ready` deltaP `17.7127` edge `0.0201` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3309` n `53` status `ready` deltaP `20.6512` edge `0.0082` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.2257` n `53` status `ready` deltaP `5.7265` edge `0.1227` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.0918` n `53` status `ready` deltaP `4.4769` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2168` n `53` status `ready` deltaP `1.8727` edge `0.0007` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3587` n `53` status `ready` deltaP `-0.2542` edge `0.0295` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6501` n `53` status `ready` deltaP `-5.1661` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1217` n `53` status `ready` deltaP `-2.6455` edge `0.013` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
