# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T19:37:28.830253+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.7216` n `53` status `ready` deltaP `59.1883` edge `7.4903` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.6656` n `53` status `ready` deltaP `47.1174` edge `5.7885` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.6527` n `53` status `ready` deltaP `41.2146` edge `1.2135` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8859` n `53` status `ready` deltaP `34.3707` edge `1.1579` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5445` n `53` status `ready` deltaP `31.2845` edge `0.8331` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5177` n `53` status `ready` deltaP `40.1467` edge `0.4092` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.7932` n `53` status `ready` deltaP `48.7028` edge `0.1723` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9262` n `53` status `ready` deltaP `41.7655` edge `0.073` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.8167` n `53` status `ready` deltaP `39.7799` edge `0.0571` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0066` n `53` status `ready` deltaP `37.1923` edge `0.0209` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9106` n `53` status `ready` deltaP `11.6936` edge `0.293` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5253` n `53` status `ready` deltaP `5.8242` edge `0.1846` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.5122` n `53` status `ready` deltaP `6.4887` edge `0.1415` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.4585` n `53` status `ready` deltaP `21.8707` edge `0.0107` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2729` n `53` status `ready` deltaP `17.1139` edge `0.0189` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.182` n `53` status `ready` deltaP `2.1721` edge `0.0016` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2999` n `53` status `ready` deltaP `0.0452` edge `0.0324` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6314` n `53` status `ready` deltaP `-4.8667` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2673` n `53` status `ready` deltaP `-4.7989` edge `0.0087` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
