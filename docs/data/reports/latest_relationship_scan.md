# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T07:07:38.043342+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6521`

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

- `news_risk_high->crypto_major_24h` score `88.773` n `53` status `ready` deltaP `53.98` edge `7.2793` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.6446` n `53` status `ready` deltaP `56.8396` edge `5.8886` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.8046` n `53` status `ready` deltaP `37.5688` edge `1.0838` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.64` n `53` status `ready` deltaP `33.1512` edge `1.0622` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0101` n `53` status `ready` deltaP `30.9797` edge `0.7906` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9004` n `33` status `ready` deltaP `18.1274` edge `0.4389` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4783` n `33` status `ready` deltaP `18.7625` edge `0.3788` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5825` n `53` status `ready` deltaP `40.5431` edge `0.1258` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2959` n `53` status `ready` deltaP `40.0886` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1359` n `53` status `ready` deltaP `37.4972` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5939` n `53` status `ready` deltaP `11.0948` edge `0.2706` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.1872` n `53` status `ready` deltaP `22.2648` edge `0.0842` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.1701` n `53` status `ready` deltaP `30.0576` edge `-0.0153` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3517` n `53` status `ready` deltaP `20.9561` edge `0.0079` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2878` n `53` status `ready` deltaP `4.926` edge `0.1708` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8069` n `53` status `ready` deltaP `12.6229` edge `0.01` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5566` n `53` status `ready` deltaP `0.5436` edge `0.1015` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.299` n `53` status `ready` deltaP `6.8721` edge `0.006` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.1937` n `33` status `ready` deltaP `12.8516` edge `-0.0172` maxDD `-1.1581`
- `market_context_high->fx_1h` score `-0.0029` n `33` status `ready` deltaP `5.5571` edge `0.0017` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
