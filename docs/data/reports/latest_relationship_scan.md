# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T04:22:33.097686+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6268`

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

- `news_risk_high->crypto_major_24h` score `89.757` n `53` status `ready` deltaP `53.98` edge `7.3613` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.3214` n `53` status `ready` deltaP `56.8396` edge `5.945` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.3647` n `53` status `ready` deltaP `36.1799` edge `1.0564` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.1641` n `53` status `ready` deltaP `34.828` edge `1.0947` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3309` n `53` status `ready` deltaP `32.1992` edge `0.8092` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.5537` n `53` status `ready` deltaP `40.5431` edge `0.1234` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2767` n `53` status `ready` deltaP `38.7167` edge `0.0392` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.793` n `53` status `ready` deltaP `11.993` edge `0.2812` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.4479` n `53` status `ready` deltaP `24.1745` edge `0.0932` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.3712` n `53` status `ready` deltaP `31.4465` edge `-0.0078` maxDD `-0.0059`
- `news_risk_high->crypto_alt_1h` score `1.4018` n `53` status `ready` deltaP `5.3751` edge `0.1773` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3747` n `53` status `ready` deltaP `21.1085` edge `0.0088` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8248` n `53` status `ready` deltaP `12.7726` edge `0.0105` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.4408` n `53` status `ready` deltaP `0.0863` edge `0.0949` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.299` n `53` status `ready` deltaP `6.8721` edge `0.006` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1461` n `53` status `ready` deltaP `2.6212` edge `0.0016` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5241` n `53` status `ready` deltaP `-1.1524` edge `0.0217` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.7567` n `53` status `ready` deltaP `-6.9625` edge `-0.0043` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6577` n `53` status `ready` deltaP `-11.917` edge `0.0061` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
