# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T05:22:34.074906+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6286`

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

- `news_risk_high->crypto_major_24h` score `89.4498` n `53` status `ready` deltaP `53.98` edge `7.3357` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.1126` n `53` status `ready` deltaP `56.8396` edge `5.9276` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.56` n `53` status `ready` deltaP `36.7007` edge `1.0692` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.9425` n `53` status `ready` deltaP `34.2183` edge `1.0803` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1801` n `53` status `ready` deltaP `31.5894` edge `0.8007` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.7818` n `32` status `ready` deltaP `17.2904` edge `0.4346` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.2906` n `32` status `ready` deltaP `17.7208` edge `0.3701` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5693` n `53` status `ready` deltaP `40.5431` edge `0.1247` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1979` n `53` status `ready` deltaP `38.1069` edge `0.0367` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6707` n `53` status `ready` deltaP `11.3942` edge `0.275` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.3468` n `53` status `ready` deltaP `23.4801` edge `0.0894` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2936` n `53` status `ready` deltaP `30.9257` edge `-0.0108` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3771` n `53` status `ready` deltaP `21.1085` edge `0.009` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3154` n `53` status `ready` deltaP `4.926` edge `0.1731` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.7853` n `53` status `ready` deltaP `12.3235` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.488` n `53` status `ready` deltaP `0.3912` edge `0.0968` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2978` n `53` status `ready` deltaP `6.8721` edge `0.0059` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.2766` n `32` status `ready` deltaP `14.4461` edge `-0.0172` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.1182` n `32` status `ready` deltaP `7.1669` edge `0.0021` maxDD `-0.1113`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
