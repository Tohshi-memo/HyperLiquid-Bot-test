# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T16:07:28.173937+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.9285` n `53` status `ready` deltaP `59.9294` edge `7.5026` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `73.378` n `53` status `ready` deltaP `49.4523` edge `5.8323` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.0583` n `53` status `ready` deltaP `43.5597` edge `1.315` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9405` n `53` status `ready` deltaP `34.828` edge `1.1594` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5859` n `53` status `ready` deltaP `31.7419` edge `0.8335` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4265` n `53` status `ready` deltaP `39.5016` edge `0.4059` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.9089` n `53` status `ready` deltaP `49.8185` edge `0.1745` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9334` n `53` status `ready` deltaP `41.7655` edge `0.0736` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.4388` n `53` status `ready` deltaP `37.8012` edge `0.0388` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0786` n `53` status `ready` deltaP `12.1427` edge `0.304` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0394` n `53` status `ready` deltaP `37.4972` edge `0.0216` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5865` n `53` status `ready` deltaP `5.8242` edge `0.1897` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.4123` n `53` status `ready` deltaP `6.1839` edge `0.1352` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3795` n `53` status `ready` deltaP `21.1085` edge `0.0092` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3652` n `53` status `ready` deltaP `18.0121` edge `0.0206` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.0786` n `53` status `ready` deltaP `4.3272` edge `0.0046` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2096` n `53` status `ready` deltaP `1.8727` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2531` n `53` status `ready` deltaP `0.1949` edge `0.0353` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6213` n `53` status `ready` deltaP `-4.717` edge `-0.0019` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1256` n `53` status `ready` deltaP `-2.6455` edge `0.0125` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
