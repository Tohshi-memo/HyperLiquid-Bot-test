# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T23:52:28.001558+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5916`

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

- `news_risk_high->crypto_major_24h` score `90.9916` n `53` status `ready` deltaP `59.0629` edge `7.4303` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2319` n `53` status `ready` deltaP `58.2911` edge `6.0112` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.5888` n `53` status `ready` deltaP `47.0259` edge `1.5861` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.6523` n `53` status `ready` deltaP `34.6756` edge `1.1364` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6719` n `53` status `ready` deltaP `32.3516` edge `0.8366` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.7338` n `53` status `ready` deltaP `48.6053` edge `0.168` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.1049` n `53` status `ready` deltaP `28.2365` edge `0.2042` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.533` n `53` status `ready` deltaP `40.2411` edge `0.0504` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0222` n `53` status `ready` deltaP `35.5482` edge `0.0191` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0076` n `53` status `ready` deltaP `37.0398` edge `0.022` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8674` n `53` status `ready` deltaP `11.993` edge `0.2874` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4725` n `53` status `ready` deltaP `5.6745` edge `0.1812` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.2891` n `53` status `ready` deltaP `4.6595` edge `0.1351` maxDD `-1.3657`
- `news_risk_high->commodity_1h` score `1.1027` n `53` status `ready` deltaP `15.7666` edge `0.0137` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.0688` n `53` status `ready` deltaP `18.3646` edge `0.0016` maxDD `-0.1305`
- `news_risk_high->fx_1h` score `0.1912` n `53` status `ready` deltaP `5.6745` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3437` n `53` status `ready` deltaP `0.5254` edge `-0.0009` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4679` n `53` status `ready` deltaP `-0.4039` edge `0.0214` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6571` n `53` status `ready` deltaP `-5.3158` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0835` n `53` status `ready` deltaP `-2.6455` edge `0.0179` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
