# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T21:22:36.219437+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9356`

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

- `market_context_high->unknown_24h` score `482.5331` n `31` status `ready` deltaP `2.0833` edge `40.1972` maxDD `0.0`
- `market_context_high->unknown_4h` score `344.2243` n `33` status `ready` deltaP `1.3904` edge `28.6866` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `62.8454` n `49` status `ready` deltaP `44.9193` edge `5.0493` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `48.1037` n `49` status `ready` deltaP `37.3264` edge `3.7598` maxDD `0.0`
- `market_context_high->equity_24h` score `29.7168` n `31` status `ready` deltaP `44.4444` edge `2.1801` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `17.4273` n `33` status `ready` deltaP `44.854` edge `1.181` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.4781` n `49` status `ready` deltaP `38.322` edge `1.1349` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.0551` n `49` status `ready` deltaP `0.5193` edge `1.0165` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `11.5894` n `49` status `ready` deltaP `30.5064` edge `0.8159` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `9.4021` n `31` status `ready` deltaP `34.1006` edge `0.5632` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.1671` n `49` status `ready` deltaP `62.8898` edge `0.3489` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `7.5393` n `49` status `ready` deltaP `27.0003` edge `0.5279` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.049` n `49` status `ready` deltaP `33.8861` edge `0.3271` maxDD `-0.5806`
- `market_context_high->crypto_alt_4h` score `5.7038` n `33` status `ready` deltaP `23.1661` edge `0.3716` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.2278` n `49` status `ready` deltaP `42.0103` edge `0.1698` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2412` n `49` status `ready` deltaP `45.0131` edge `0.0723` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.6392` n `33` status `ready` deltaP `11.654` edge `0.2558` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2438` n `31` status `ready` deltaP `24.3671` edge `0.1466` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.6912` n `31` status `ready` deltaP `13.3177` edge `0.1825` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6181` n `49` status `ready` deltaP `32.6655` edge `0.0185` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
