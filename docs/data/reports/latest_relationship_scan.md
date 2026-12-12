# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T00:22:25.949166+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `519.2543` n `31` status `ready` deltaP `2.0833` edge `43.2573` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.9215` n `33` status `ready` deltaP `1.3904` edge `30.4947` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `67.1755` n `47` status `ready` deltaP `48.7404` edge `5.3075` maxDD `-2.4246`
- `news_risk_high->unknown_1h` score `48.9894` n `47` status `ready` deltaP `2.599` edge `4.0805` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `48.9055` n `47` status `ready` deltaP `36.4583` edge `3.8324` maxDD `0.0`
- `market_context_high->equity_24h` score `29.2295` n `31` status `ready` deltaP `43.2292` edge `2.1476` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4092` n `47` status `ready` deltaP `36.8462` edge `1.139` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.1211` n `33` status `ready` deltaP `43.4821` edge `1.0813` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.701` n `47` status `ready` deltaP `32.5214` edge `0.7972` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `9.0094` n `47` status `ready` deltaP `61.414` edge `0.3456` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2623` n `31` status `ready` deltaP `33.2325` edge `0.474` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `6.7169` n `47` status `ready` deltaP `37.3596` edge `0.3596` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.1877` n `47` status `ready` deltaP `25.6746` edge `0.4241` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5177` n `47` status `ready` deltaP `44.0086` edge `0.1714` maxDD `-0.065`
- `news_risk_high->commodity_4h` score `4.6588` n `47` status `ready` deltaP `48.8129` edge `0.0768` maxDD `-0.1187`
- `market_context_high->crypto_alt_4h` score `4.5476` n `33` status `ready` deltaP `22.7088` edge `0.2783` maxDD `-2.0577`
- `market_context_high->index_24h` score `3.0406` n `31` status `ready` deltaP `22.4574` edge `0.1424` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.995` n `33` status `ready` deltaP `10.3067` edge `0.2111` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.599` n `47` status `ready` deltaP `32.6674` edge `0.0169` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4805` n `31` status `ready` deltaP `11.9288` edge `0.1742` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
