# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T08:07:33.733297+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6150`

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

- `news_risk_high->crypto_major_24h` score `91.93` n `53` status `ready` deltaP `60.6227` edge `7.4981` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.0934` n `53` status `ready` deltaP `54.3049` edge `5.9429` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.6959` n `53` status `ready` deltaP `46.6793` edge `1.514` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0325` n `53` status `ready` deltaP `35.4378` edge `1.163` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6293` n `53` status `ready` deltaP `31.8943` edge `0.8361` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.089` n `53` status `ready` deltaP `51.7249` edge `0.1768` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `6.0564` n `53` status `ready` deltaP `33.9557` edge `0.3287` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.667` n `53` status `ready` deltaP `40.8508` edge `0.0575` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1262` n `53` status `ready` deltaP `36.0681` edge `0.0243` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0782` n `53` status `ready` deltaP `37.802` edge `0.0228` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9598` n `53` status `ready` deltaP `11.8433` edge `0.2961` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.421` n `53` status `ready` deltaP `4.926` edge `0.1819` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2987` n `53` status `ready` deltaP `19.889` edge `0.0106` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2034` n `53` status `ready` deltaP `16.8145` edge `0.0151` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.341` n `53` status `ready` deltaP `2.6778` edge `0.0693` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1685` n `53` status `ready` deltaP `5.3751` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2251` n `53` status `ready` deltaP `1.723` edge `0.001` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7194` n `53` status `ready` deltaP `-6.3637` edge `-0.0035` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.752` n `53` status `ready` deltaP `-2.2003` edge `0.0097` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0486` n `53` status `ready` deltaP `-1.7789` edge `0.0166` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
