# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T04:52:28.015745+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.6262` n `53` status `ready` deltaP `53.98` edge `7.3504` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.2302` n `53` status `ready` deltaP `56.8396` edge `5.9374` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.4789` n `53` status `ready` deltaP `36.5271` edge `1.0636` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.0857` n `53` status `ready` deltaP `34.5231` edge `1.0902` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2729` n `53` status `ready` deltaP `31.8943` edge `0.8064` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.2338` n `30` status `ready` deltaP `15.0898` edge `0.4036` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `4.7388` n `30` status `ready` deltaP `15.7285` edge `0.3374` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5621` n `53` status `ready` deltaP `40.5431` edge `0.1241` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2448` n `53` status `ready` deltaP `39.4789` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.2367` n `53` status `ready` deltaP `38.4118` edge `0.0379` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.745` n `53` status `ready` deltaP `11.6936` edge `0.2792` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.3974` n `53` status `ready` deltaP `23.8273` edge `0.0913` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.3243` n `53` status `ready` deltaP `31.0993` edge `-0.0094` maxDD `-0.0059`
- `news_risk_high->crypto_alt_1h` score `1.3778` n `53` status `ready` deltaP `5.2254` edge `0.1763` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3771` n `53` status `ready` deltaP `21.1085` edge `0.009` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.8117` n `53` status `ready` deltaP `12.6229` edge `0.0104` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5` n `53` status `ready` deltaP `0.3912` edge `0.0978` maxDD `-1.3657`
- `market_context_high->fx_1h` score `0.3778` n `30` status `ready` deltaP `10.7086` edge `0.0031` maxDD `-0.0848`
- `news_risk_high->fx_1h` score `0.299` n `53` status `ready` deltaP `6.8721` edge `0.006` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.138` n `30` status `ready` deltaP `12.2455` edge `-0.0203` maxDD `-1.1581`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
