# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T10:51:22.330442+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.278` n `53` status `ready` deltaP `60.6227` edge `7.5271` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.5833` n `53` status `ready` deltaP `52.3985` edge `5.9131` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.0181` n `53` status `ready` deltaP `45.8127` edge `1.4633` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0217` n `53` status `ready` deltaP `35.4378` edge `1.1621` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.4303` n `53` status `ready` deltaP `31.1321` edge `0.8246` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.6374` n `53` status `ready` deltaP `35.8621` edge `0.3644` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.0914` n `53` status `ready` deltaP `51.7249` edge `0.177` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.691` n `53` status `ready` deltaP `40.8508` edge `0.0595` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.161` n `53` status `ready` deltaP `36.0681` edge `0.0272` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0413` n `53` status `ready` deltaP `12.4421` edge `0.2989` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0344` n `53` status `ready` deltaP `37.3447` edge `0.0222` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4414` n `53` status `ready` deltaP `5.2254` edge `0.1816` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3837` n `53` status `ready` deltaP `20.6512` edge `0.0126` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1363` n `53` status `ready` deltaP `16.2157` edge `0.0135` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5793` n `53` status `ready` deltaP `3.2875` edge `0.0851` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1828` n `53` status `ready` deltaP `5.5248` edge `0.0053` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1341` n `53` status `ready` deltaP `2.6212` edge `0.0026` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.5158` n `53` status `ready` deltaP `-1.0027` edge `0.0214` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6586` n `53` status `ready` deltaP `-5.3158` edge `-0.0027` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0995` n `53` status `ready` deltaP `-2.4722` edge `0.0147` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
