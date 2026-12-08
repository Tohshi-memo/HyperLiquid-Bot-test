# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T06:37:24.561596+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.7212` n `53` status `ready` deltaP `60.6227` edge `7.4807` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.347` n `53` status `ready` deltaP `55.3448` edge `5.9571` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.9959` n `53` status `ready` deltaP `46.6793` edge `1.539` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0361` n `53` status `ready` deltaP `35.4378` edge `1.1633` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6893` n `53` status `ready` deltaP `31.8943` edge `0.8411` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0854` n `53` status `ready` deltaP `51.7249` edge `0.1765` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.7308` n `53` status `ready` deltaP `32.9158` edge `0.3085` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.752` n `53` status `ready` deltaP `41.613` edge `0.0595` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1087` n `53` status `ready` deltaP `35.8948` edge `0.024` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.077` n `53` status `ready` deltaP `37.802` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8495` n `53` status `ready` deltaP `11.0948` edge `0.2919` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.3671` n `53` status `ready` deltaP `4.4769` edge `0.1804` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2322` n `53` status `ready` deltaP `19.4317` edge `0.0081` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2274` n `53` status `ready` deltaP `16.9642` edge `0.0161` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.2306` n `53` status `ready` deltaP `2.6778` edge `0.0601` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2719` n `53` status `ready` deltaP `1.2739` edge `0.0001` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7373` n `53` status `ready` deltaP `-6.6631` edge `-0.0038` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.8011` n `53` status `ready` deltaP `-2.4997` edge `0.0076` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0302` n `53` status `ready` deltaP `-1.6056` edge `0.0178` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
