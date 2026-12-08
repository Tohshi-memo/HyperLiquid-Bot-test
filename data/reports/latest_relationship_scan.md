# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T22:22:28.327373+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5961`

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

- `news_risk_high->crypto_major_24h` score `91.2834` n `53` status `ready` deltaP `57.6258` edge `7.4642` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.1685` n `53` status `ready` deltaP `45.2077` edge `5.7598` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.8017` n `53` status `ready` deltaP `39.6521` edge `1.153` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3514` n `53` status `ready` deltaP `32.9987` edge `1.1225` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1491` n `53` status `ready` deltaP `29.9126` edge `0.8093` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5057` n `53` status `ready` deltaP `40.1467` edge `0.4082` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.6389` n `53` status `ready` deltaP `47.3139` edge `0.1687` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.1915` n `53` status `ready` deltaP `41.6896` edge `0.0756` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9042` n `53` status `ready` deltaP `41.4606` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8921` n `53` status `ready` deltaP `35.8203` edge `0.0205` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8531` n `53` status `ready` deltaP `11.3942` edge `0.2902` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4881` n `53` status `ready` deltaP `5.8242` edge `0.1815` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3409` n `53` status `ready` deltaP `20.9561` edge `0.007` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3005` n `53` status `ready` deltaP `17.4133` edge `0.0192` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.1419` n `53` status `ready` deltaP `4.9643` edge `0.1208` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1649` n `53` status `ready` deltaP `5.3751` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2096` n `53` status `ready` deltaP `1.8727` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4079` n `53` status `ready` deltaP `-0.4039` edge `0.0264` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6407` n `53` status `ready` deltaP `-5.0164` edge `-0.0024` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3962` n `53` status `ready` deltaP `-6.7086` edge `0.0049` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
