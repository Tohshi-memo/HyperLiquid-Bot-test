# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T20:37:30.253125+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11284`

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

- `news_risk_high->unknown_24h` score `672.9174` n `51` status `ready` deltaP `3.4722` edge `56.0533` maxDD `0.0`
- `risk_on_high->unknown_24h` score `623.3514` n `54` status `ready` deltaP `3.4722` edge `51.9228` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `623.3514` n `54` status `ready` deltaP `3.4722` edge `51.9228` maxDD `0.0`
- `market_context_high->unknown_24h` score `490.7022` n `235` status `ready` deltaP `3.4722` edge `40.8687` maxDD `0.0`
- `risk_on_high->unknown_4h` score `198.66` n `54` status `ready` deltaP `5.6402` edge `16.5174` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `198.66` n `54` status `ready` deltaP `5.6402` edge `16.5174` maxDD `0.0`
- `news_risk_high->unknown_4h` score `132.0744` n `58` status `ready` deltaP `5.6402` edge `10.9686` maxDD `0.0`
- `market_context_high->unknown_4h` score `111.8391` n `245` status `ready` deltaP `1.5586` edge `9.3268` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `52.3472` n `58` status `ready` deltaP `-3.1644` edge `4.4049` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.4572` n `54` status `ready` deltaP `-7.8898` edge `3.1177` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.4572` n `54` status `ready` deltaP `-7.8898` edge `3.1177` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.3325` n `245` status `ready` deltaP `0.0165` edge `2.0546` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2335` n `51` status `ready` deltaP `44.9857` edge `0.3961` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4669` n `54` status `ready` deltaP `65.2777` edge `0.117` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4669` n `54` status `ready` deltaP `65.2777` edge `0.117` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9717` n `51` status `ready` deltaP `34.4362` edge `0.1425` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.9598` n `51` status `ready` deltaP `16.9118` edge `0.67` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2458` n `54` status `ready` deltaP `19.0831` edge `0.0127` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2458` n `54` status `ready` deltaP `19.0831` edge `0.0127` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8197` n `58` status `ready` deltaP `12.1464` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
