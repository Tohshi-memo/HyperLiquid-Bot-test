# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T22:52:34.329792+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5980`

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

- `news_risk_high->crypto_major_24h` score `90.9285` n `53` status `ready` deltaP `58.8896` edge `7.4262` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2679` n `53` status `ready` deltaP `58.2911` edge `6.0142` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.3725` n `53` status `ready` deltaP `46.3327` edge `1.5727` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4684` n `53` status `ready` deltaP `34.1317` edge `1.1247` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5045` n `53` status `ready` deltaP `31.9692` edge `0.8252` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6388` n `53` status `ready` deltaP `47.9121` edge `0.1647` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `3.879` n `53` status `ready` deltaP `27.5432` edge `0.19` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.4646` n `53` status `ready` deltaP `39.7002` edge `0.0483` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `2.9783` n `53` status `ready` deltaP `35.3749` edge `0.0166` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `2.9636` n `53` status `ready` deltaP `36.5039` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8866` n `53` status `ready` deltaP `12.1427` edge `0.288` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4713` n `53` status `ready` deltaP `5.6745` edge `0.1811` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.44` n `53` status `ready` deltaP `4.5806` edge `0.1482` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.1111` n `53` status `ready` deltaP `18.7588` edge `0.0025` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0764` n `53` status `ready` deltaP `15.4672` edge `0.0135` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1792` n `53` status `ready` deltaP `5.5248` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2982` n `53` status `ready` deltaP `0.9745` edge `-0.0001` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4691` n `53` status `ready` deltaP `-0.2542` edge `0.0203` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6579` n `53` status `ready` deltaP `-5.3158` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.1258` n `53` status `ready` deltaP `-3.3387` edge `0.0171` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
