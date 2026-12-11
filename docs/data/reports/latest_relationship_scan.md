# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T23:37:43.386232+00:00`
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

- `market_context_high->unknown_24h` score `511.8059` n `31` status `ready` deltaP `2.0833` edge `42.6366` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.5387` n `33` status `ready` deltaP `1.3904` edge `30.4628` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `61.8633` n `49` status `ready` deltaP `45.0929` edge `4.9663` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `46.9939` n `49` status `ready` deltaP `36.4583` edge `3.6731` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.4382` n `49` status `ready` deltaP `0.9684` edge `2.7121` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.3267` n `31` status `ready` deltaP `43.2292` edge `2.1557` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2729` n `33` status `ready` deltaP `43.9394` edge `1.0909` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.0881` n `49` status `ready` deltaP `37.1068` edge `1.1105` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.435` n `49` status `ready` deltaP `29.5918` edge `0.7258` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `8.9828` n `49` status `ready` deltaP `61.5009` edge `0.3428` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.2923` n `31` status `ready` deltaP `33.2325` edge `0.4765` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.3796` n `49` status `ready` deltaP `26.543` edge `0.4343` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.3149` n `49` status `ready` deltaP `34.0597` edge `0.3481` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.0807` n `49` status `ready` deltaP `40.6214` edge `0.1668` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `4.544` n `33` status `ready` deltaP `22.7088` edge `0.278` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.2628` n `49` status `ready` deltaP `45.0131` edge `0.0741` maxDD `-0.183`
- `market_context_high->index_24h` score `3.0967` n `31` status `ready` deltaP `22.9782` edge `0.1436` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `3.0382` n `33` status `ready` deltaP `10.6061` edge `0.2127` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6338` n `49` status `ready` deltaP `32.818` edge `0.0188` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.5069` n `31` status `ready` deltaP `11.9288` edge `0.1764` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
