# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T09:37:25.555509+00:00`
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

- `news_risk_high->crypto_major_24h` score `92.2156` n `53` status `ready` deltaP `60.6227` edge `7.5219` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.8891` n `53` status `ready` deltaP `53.2651` edge `5.9328` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.4211` n `53` status `ready` deltaP `46.6793` edge `1.4911` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0481` n `53` status `ready` deltaP `35.4378` edge `1.1643` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5681` n `53` status `ready` deltaP `31.8943` edge `0.831` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.3736` n `53` status `ready` deltaP `34.9956` edge `0.3482` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.1077` n `53` status `ready` deltaP `51.8982` edge `0.1772` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.655` n `53` status `ready` deltaP `40.8508` edge `0.0565` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.155` n `53` status `ready` deltaP `36.0681` edge `0.0267` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0514` n `53` status `ready` deltaP `37.4972` edge `0.0226` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9538` n `53` status `ready` deltaP `11.8433` edge `0.2956` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4018` n `53` status `ready` deltaP `4.926` edge `0.1803` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3691` n `53` status `ready` deltaP `20.4987` edge `0.0124` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1674` n `53` status `ready` deltaP `16.5151` edge `0.0141` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.4706` n `53` status `ready` deltaP `2.6778` edge `0.0801` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.208` n `53` status `ready` deltaP `5.8242` edge `0.0054` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.194` n `53` status `ready` deltaP `2.0224` edge `0.0016` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.6728` n `53` status `ready` deltaP `-1.7512` edge `0.0133` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6952` n `53` status `ready` deltaP `-5.9146` edge `-0.0034` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0932` n `53` status `ready` deltaP `-2.4722` edge `0.0155` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
