# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T01:37:30.550932+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11071`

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

- `news_risk_high->unknown_24h` score `774.6889` n `40` status `ready` deltaP `3.6458` edge `64.5331` maxDD `0.0`
- `risk_on_high->unknown_24h` score `668.5993` n `54` status `ready` deltaP `3.6458` edge `55.6923` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `668.5993` n `54` status `ready` deltaP `3.6458` edge `55.6923` maxDD `0.0`
- `market_context_high->unknown_24h` score `535.9501` n `235` status `ready` deltaP `3.6458` edge `44.6382` maxDD `0.0`
- `risk_on_high->unknown_4h` score `231.0564` n `54` status `ready` deltaP `5.6402` edge `19.2171` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `231.0564` n `54` status `ready` deltaP `5.6402` edge `19.2171` maxDD `0.0`
- `market_context_high->unknown_4h` score `144.2355` n `245` status `ready` deltaP `1.5586` edge `12.0265` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `99.9636` n `47` status `ready` deltaP `5.6402` edge `8.2927` maxDD `0.0`
- `news_risk_high->unknown_1h` score `63.1253` n `47` status `ready` deltaP `-6.2429` edge `5.3236` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.6904` n `54` status `ready` deltaP `-7.7401` edge `4.0528` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.6904` n `54` status `ready` deltaP `-7.7401` edge `4.0528` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5657` n `245` status `ready` deltaP `0.1662` edge `2.9897` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `9.7946` n `40` status `ready` deltaP `33.9931` edge `1.2031` maxDD `-11.2538`
- `news_risk_high->equity_24h` score `9.5108` n `40` status `ready` deltaP `48.4722` edge `0.4793` maxDD `-0.1239`
- `news_risk_high->metal_24h` score `6.742` n `40` status `ready` deltaP `52.4306` edge `0.2123` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.532` n `54` status `ready` deltaP `65.9722` edge `0.1178` maxDD `-0.0622`
- `news_risk_high->crypto_alt_24h` score `3.4318` n `40` status `ready` deltaP `6.7014` edge `0.6543` maxDD `-15.3868`
- `news_risk_high->metal_4h` score `1.5115` n `47` status `ready` deltaP `23.5469` edge `0.0007` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `1.4821` n `54` status `ready` deltaP `21.827` edge `0.0141` maxDD `-0.2218`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
