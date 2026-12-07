# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T05:07:27.584509+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.5338` n `53` status `ready` deltaP `53.98` edge `7.3427` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.1702` n `53` status `ready` deltaP `56.8396` edge `5.9324` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.5113` n `53` status `ready` deltaP `36.5271` edge `1.0663` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.0111` n `53` status `ready` deltaP `34.3707` edge `1.085` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2223` n `53` status `ready` deltaP `31.7419` edge `0.8032` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.4654` n `31` status `ready` deltaP `16.2304` edge `0.4153` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.9451` n `31` status `ready` deltaP `16.7616` edge `0.3477` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5657` n `53` status `ready` deltaP `40.5431` edge `0.1244` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.2161` n `53` status `ready` deltaP `38.2594` edge `0.0372` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7079` n `53` status `ready` deltaP `11.5439` edge `0.2771` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.3727` n `53` status `ready` deltaP `23.6537` edge `0.0904` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.3008` n `53` status `ready` deltaP `30.9257` edge `-0.0102` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3747` n `53` status `ready` deltaP `21.1085` edge `0.0088` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.349` n `53` status `ready` deltaP `5.0757` edge `0.1749` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.7973` n `53` status `ready` deltaP `12.4732` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.4868` n `53` status `ready` deltaP `0.3912` edge `0.0967` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2978` n `53` status `ready` deltaP `6.8721` edge `0.0059` maxDD `-0.1517`
- `market_context_high->fx_1h` score `0.2483` n `31` status `ready` deltaP `8.8806` edge `0.0029` maxDD `-0.0882`
- `market_context_high->commodity_1h` score `0.2059` n `31` status `ready` deltaP `13.3861` edge `-0.0192` maxDD `-1.1581`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
