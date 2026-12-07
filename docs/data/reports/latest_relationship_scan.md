# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T00:52:25.351622+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5861`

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

- `news_risk_high->crypto_major_24h` score `91.4369` n `39` status `ready` deltaP `49.2388` edge `7.5329` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.3481` n `39` status `ready` deltaP `54.8077` edge `6.0441` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `19.9136` n `39` status `ready` deltaP `41.3194` edge `1.384` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.1751` n `53` status `ready` deltaP `34.9805` edge `1.0946` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3581` n `53` status `ready` deltaP `31.8943` edge `0.8135` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.6902` n `39` status `ready` deltaP `40.2244` edge `0.1369` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.5072` n `39` status `ready` deltaP `35.5903` edge `0.055` maxDD `0.0`
- `news_risk_high->commodity_4h` score `3.3035` n `53` status `ready` deltaP `39.0216` edge `0.0394` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2689` n `53` status `ready` deltaP `39.6313` edge `0.0265` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6863` n `53` status `ready` deltaP `11.2445` edge `0.2773` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.7021` n `39` status `ready` deltaP `17.4813` edge `0.0715` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3766` n `53` status `ready` deltaP `5.0757` edge `0.1772` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3117` n `53` status `ready` deltaP `20.6512` edge `0.0066` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8093` n `53` status `ready` deltaP `12.6229` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3553` n `53` status `ready` deltaP `7.4709` edge `0.0067` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.2123` n `53` status `ready` deltaP `-2.0478` edge `0.0547` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2168` n `53` status `ready` deltaP `2.0224` edge `-0.0003` maxDD `-0.1665`
- `news_risk_high->fx_24h` score `-0.2864` n `39` status `ready` deltaP `1.6293` edge `0.025` maxDD `-0.8063`
- `news_risk_high->equity_1h` score `-0.71` n `53` status `ready` deltaP `-2.2003` edge `0.0132` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.8027` n `53` status `ready` deltaP `-7.711` edge `-0.0052` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
