# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T01:07:37.367884+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5885`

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

- `news_risk_high->crypto_major_24h` score `91.45` n `40` status `ready` deltaP `49.6875` edge `7.531` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.1318` n `40` status `ready` deltaP `55.0` edge `6.0248` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.9724` n `40` status `ready` deltaP `38.9931` edge `1.3322` maxDD `-0.5566`
- `news_risk_high->crypto_major_4h` score `15.2329` n `53` status `ready` deltaP `35.1329` edge `1.0984` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3979` n `53` status `ready` deltaP `32.0467` edge `0.8158` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.4702` n `40` status `ready` deltaP `38.0903` edge `0.1328` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.4345` n `40` status `ready` deltaP `35.4167` edge `0.0501` maxDD `0.0`
- `news_risk_high->commodity_4h` score `3.3277` n `53` status `ready` deltaP `39.174` edge `0.0404` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2677` n `53` status `ready` deltaP `39.6313` edge `0.0264` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6947` n `53` status `ready` deltaP `11.2445` edge `0.278` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.5053` n `40` status `ready` deltaP `16.0069` edge `0.0691` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3826` n `53` status `ready` deltaP `5.0757` edge `0.1777` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3129` n `53` status `ready` deltaP `20.6512` edge `0.0067` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.826` n `53` status `ready` deltaP `12.7726` edge `0.0106` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3421` n `53` status `ready` deltaP `7.3212` edge `0.0066` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.1557` n `53` status `ready` deltaP `-1.8954` edge `0.0584` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2132` n `53` status `ready` deltaP `2.0224` edge `0.0` maxDD `-0.1665`
- `news_risk_high->fx_24h` score `-0.3926` n `40` status `ready` deltaP `0.3472` edge `0.0241` maxDD `-0.8063`
- `news_risk_high->equity_1h` score `-0.692` n `53` status `ready` deltaP `-2.2003` edge `0.0147` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.8003` n `53` status `ready` deltaP `-7.711` edge `-0.0049` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
