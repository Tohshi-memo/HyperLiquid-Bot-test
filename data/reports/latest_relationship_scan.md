# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T00:37:29.864453+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5857`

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

- `news_risk_high->crypto_major_24h` score `91.1351` n `38` status `ready` deltaP `48.7664` edge `7.5109` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.3883` n `38` status `ready` deltaP `54.6053` edge `6.0488` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.1644` n `38` status `ready` deltaP `41.3194` edge `1.4049` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.1389` n `53` status `ready` deltaP `34.828` edge `1.0926` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3303` n `53` status `ready` deltaP `31.7419` edge `0.8122` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.6908` n `38` status `ready` deltaP `40.022` edge `0.1383` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.5247` n `38` status `ready` deltaP `35.7639` edge `0.0553` maxDD `0.0`
- `news_risk_high->commodity_4h` score `3.2829` n `53` status `ready` deltaP `38.8691` edge `0.0387` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2689` n `53` status `ready` deltaP `39.6313` edge `0.0265` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7091` n `53` status `ready` deltaP `11.3942` edge `0.2782` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.9086` n `38` status `ready` deltaP `19.0332` edge `0.0742` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.391` n `53` status `ready` deltaP `5.2254` edge `0.1774` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3129` n `53` status `ready` deltaP `20.6512` edge `0.0067` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.7949` n `53` status `ready` deltaP `12.4732` edge `0.01` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3553` n `53` status `ready` deltaP `7.4709` edge `0.0067` maxDD `-0.1517`
- `news_risk_high->fx_24h` score `-0.172` n `38` status `ready` deltaP `2.9788` edge `0.0265` maxDD `-0.8063`
- `news_risk_high->metal_1h` score `-0.23` n `53` status `ready` deltaP `1.8727` edge `-0.0004` maxDD `-0.1665`
- `news_risk_high->equity_4h` score `-0.2521` n `53` status `ready` deltaP `-2.2003` edge `0.0524` maxDD `-1.3657`
- `news_risk_high->equity_1h` score `-0.7196` n `53` status `ready` deltaP `-2.2003` edge `0.0124` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.805` n `53` status `ready` deltaP `-7.711` edge `-0.0055` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
