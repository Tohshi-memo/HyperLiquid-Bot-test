# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T01:22:26.662090+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.2357` n `41` status `ready` deltaP `50.1143` edge `7.5103` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.8981` n `41` status `ready` deltaP `55.1829` edge `6.0041` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.1408` n `41` status `ready` deltaP `36.7887` edge `1.2866` maxDD `-0.9432`
- `news_risk_high->crypto_major_4h` score `15.2775` n `53` status `ready` deltaP `35.2853` edge `1.1011` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4173` n `53` status `ready` deltaP `32.1992` edge `0.8164` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.2701` n `41` status `ready` deltaP `36.0688` edge `0.1296` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.3534` n `41` status `ready` deltaP `35.2431` edge `0.0445` maxDD `0.0`
- `news_risk_high->commodity_4h` score `3.3471` n `53` status `ready` deltaP `39.3264` edge `0.041` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2665` n `53` status `ready` deltaP `39.6313` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7067` n `53` status `ready` deltaP `11.2445` edge `0.279` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.5816` n `41` status `ready` deltaP `16.8699` edge `0.0697` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3802` n `53` status `ready` deltaP `5.0757` edge `0.1775` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3105` n `53` status `ready` deltaP `20.6512` edge `0.0065` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8272` n `53` status `ready` deltaP `12.7726` edge `0.0107` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.329` n `53` status `ready` deltaP `7.1715` edge `0.0065` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.1087` n `53` status `ready` deltaP `-1.743` edge `0.0613` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2096` n `53` status `ready` deltaP `2.0224` edge `0.0003` maxDD `-0.1665`
- `news_risk_high->fx_24h` score `-0.4955` n `41` status `ready` deltaP `-0.8723` edge `0.0232` maxDD `-0.8063`
- `news_risk_high->equity_1h` score `-0.6812` n `53` status `ready` deltaP `-2.2003` edge `0.0156` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7988` n `53` status `ready` deltaP `-7.711` edge `-0.0047` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
