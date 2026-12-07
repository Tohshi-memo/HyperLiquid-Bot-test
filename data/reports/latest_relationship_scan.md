# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T06:52:27.093950+00:00`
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

- `news_risk_high->crypto_major_24h` score `88.893` n `53` status `ready` deltaP `53.98` edge `7.2893` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7202` n `53` status `ready` deltaP `56.8396` edge `5.8949` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.7914` n `53` status `ready` deltaP `37.5688` edge `1.0827` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6846` n `53` status `ready` deltaP `33.3036` edge `1.0649` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0391` n `53` status `ready` deltaP `31.1321` edge `0.792` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9327` n `33` status `ready` deltaP `18.2771` edge `0.4406` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5047` n `33` status `ready` deltaP `18.9122` edge `0.38` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5825` n `53` status `ready` deltaP `40.5431` edge `0.1258` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2959` n `53` status `ready` deltaP `40.0886` edge `0.0257` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1505` n `53` status `ready` deltaP `37.6496` edge `0.0358` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6263` n `53` status `ready` deltaP `11.2445` edge `0.2723` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.2095` n `53` status `ready` deltaP `22.4384` edge `0.0849` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.19` n `53` status `ready` deltaP `30.2313` edge `-0.0148` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3517` n `53` status `ready` deltaP `20.9561` edge `0.0079` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3142` n `53` status `ready` deltaP `5.0757` edge `0.172` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8093` n `53` status `ready` deltaP `12.6229` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5506` n `53` status `ready` deltaP `0.5436` edge `0.101` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.3122` n `53` status `ready` deltaP `7.0218` edge `0.0061` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.1953` n `33` status `ready` deltaP `12.8516` edge `-0.017` maxDD `-1.1581`
- `market_context_high->fx_1h` score `0.0057` n `33` status `ready` deltaP `5.7068` edge `0.0018` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
