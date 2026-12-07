# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T01:29:16.874061+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5827`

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

- `news_risk_high->crypto_major_24h` score `91.2597` n `41` status `ready` deltaP `50.1143` edge `7.5123` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.9341` n `41` status `ready` deltaP `55.1829` edge `6.0071` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `18.2394` n `41` status `ready` deltaP `36.7887` edge `1.2919` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.2763` n `53` status `ready` deltaP `35.2853` edge `1.101` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4149` n `53` status `ready` deltaP `32.1992` edge `0.8162` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.4597` n `41` status `ready` deltaP `38.3342` edge `0.1303` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `3.3702` n `41` status `ready` deltaP `35.2431` edge `0.0459` maxDD `0.0`
- `news_risk_high->commodity_4h` score `3.3483` n `53` status `ready` deltaP `39.3264` edge `0.0411` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2665` n `53` status `ready` deltaP `39.6313` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7043` n `53` status `ready` deltaP `11.2445` edge `0.2788` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `1.5732` n `41` status `ready` deltaP `16.8699` edge `0.069` maxDD `-0.6961`
- `news_risk_high->crypto_alt_1h` score `1.3778` n `53` status `ready` deltaP `5.0757` edge `0.1773` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2971` n `53` status `ready` deltaP `20.4987` edge `0.0064` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8272` n `53` status `ready` deltaP `12.7726` edge `0.0107` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.3409` n `53` status `ready` deltaP `7.3212` edge `0.0065` maxDD `-0.1517`
- `news_risk_high->equity_4h` score `-0.1123` n `53` status `ready` deltaP `-1.743` edge `0.061` maxDD `-1.3657`
- `news_risk_high->metal_1h` score `-0.2108` n `53` status `ready` deltaP `2.0224` edge `0.0002` maxDD `-0.1665`
- `news_risk_high->fx_24h` score `-0.4986` n `41` status `ready` deltaP `-0.8723` edge `0.0228` maxDD `-0.8063`
- `news_risk_high->equity_1h` score `-0.686` n `53` status `ready` deltaP `-2.2003` edge `0.0152` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7988` n `53` status `ready` deltaP `-7.711` edge `-0.0047` maxDD `-0.7041`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
