# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T10:07:28.296218+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.2516` n `53` status `ready` deltaP `60.6227` edge `7.5249` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.7749` n `53` status `ready` deltaP `52.9185` edge `5.9256` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.2793` n `53` status `ready` deltaP `46.3327` edge `1.4816` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0361` n `53` status `ready` deltaP `35.4378` edge `1.1633` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5113` n `53` status `ready` deltaP `31.5894` edge `0.8283` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.483` n `53` status `ready` deltaP `35.3422` edge `0.355` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.1077` n `53` status `ready` deltaP `51.8982` edge `0.1772` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.667` n `53` status `ready` deltaP `40.8508` edge `0.0575` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1574` n `53` status `ready` deltaP `36.0681` edge `0.0269` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0502` n `53` status `ready` deltaP `37.4972` edge `0.0225` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9718` n `53` status `ready` deltaP `11.993` edge `0.2961` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.3839` n `53` status `ready` deltaP `4.7763` edge `0.1798` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3837` n `53` status `ready` deltaP `20.6512` edge `0.0126` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1818` n `53` status `ready` deltaP `16.6648` edge `0.0143` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.531` n `53` status `ready` deltaP `2.9826` edge `0.0831` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.22` n `53` status `ready` deltaP `5.9739` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1808` n `53` status `ready` deltaP `2.1721` edge `0.0017` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6105` n `53` status `ready` deltaP `-1.4518` edge `0.0165` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6859` n `53` status `ready` deltaP `-5.7649` edge `-0.0032` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0956` n `53` status `ready` deltaP `-2.4722` edge `0.0152` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
