# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T13:22:26.926464+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11002`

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

- `news_risk_high->unknown_24h` score `638.5927` n `53` status `ready` deltaP `2.6042` edge `53.1987` maxDD `0.0`
- `risk_on_high->unknown_24h` score `551.3779` n `54` status `ready` deltaP `2.6042` edge `45.9308` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `551.3779` n `54` status `ready` deltaP `2.6042` edge `45.9308` maxDD `0.0`
- `market_context_high->unknown_24h` score `418.7287` n `235` status `ready` deltaP `2.6042` edge `34.8767` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.7112` n `54` status `ready` deltaP `5.6402` edge `14.105` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.7112` n `54` status `ready` deltaP `5.6402` edge `14.105` maxDD `0.0`
- `news_risk_high->unknown_4h` score `139.3248` n `53` status `ready` deltaP `5.6402` edge `11.5728` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.3292` n `235` status `ready` deltaP `1.3849` edge `8.3688` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `59.028` n `55` status `ready` deltaP `-6.9543` edge `4.9869` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.1739` n `54` status `ready` deltaP `-7.291` edge `3.0901` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.1739` n `54` status `ready` deltaP `-7.291` edge `3.0901` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.0492` n `245` status `ready` deltaP `0.6153` edge `2.027` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3056` n `53` status `ready` deltaP `45.9021` edge `0.396` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.339` n `54` status `ready` deltaP `63.8888` edge `0.1156` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.339` n `54` status `ready` deltaP `63.8888` edge `0.1156` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6994` n `53` status `ready` deltaP `33.1925` edge `0.1281` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.8297` n `53` status `ready` deltaP `17.4955` edge `0.6764` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6631` n `55` status `ready` deltaP `14.0855` edge `0.0147` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
