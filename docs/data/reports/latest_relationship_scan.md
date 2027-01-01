# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T20:22:27.402255+00:00`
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

- `news_risk_high->unknown_24h` score `670.4694` n `51` status `ready` deltaP `3.4722` edge `55.8493` maxDD `0.0`
- `risk_on_high->unknown_24h` score `620.9034` n `54` status `ready` deltaP `3.4722` edge `51.7188` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `620.9034` n `54` status `ready` deltaP `3.4722` edge `51.7188` maxDD `0.0`
- `market_context_high->unknown_24h` score `488.2542` n `235` status `ready` deltaP `3.4722` edge `40.6647` maxDD `0.0`
- `risk_on_high->unknown_4h` score `198.6576` n `54` status `ready` deltaP `5.6402` edge `16.5172` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `198.6576` n `54` status `ready` deltaP `5.6402` edge `16.5172` maxDD `0.0`
- `news_risk_high->unknown_4h` score `132.072` n `58` status `ready` deltaP `5.6402` edge `10.9684` maxDD `0.0`
- `market_context_high->unknown_4h` score `111.8367` n `245` status `ready` deltaP `1.5586` edge `9.3266` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `52.0376` n `58` status `ready` deltaP `-3.1644` edge `4.3791` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.1476` n `54` status `ready` deltaP `-7.8898` edge `3.0919` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.1476` n `54` status `ready` deltaP `-7.8898` edge `3.0919` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.0229` n `245` status `ready` deltaP `0.0165` edge `2.0288` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.2184` n `51` status `ready` deltaP `44.812` edge `0.396` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4669` n `54` status `ready` deltaP `65.2777` edge `0.117` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4669` n `54` status `ready` deltaP `65.2777` edge `0.117` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9705` n `51` status `ready` deltaP `34.4362` edge `0.1424` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.9844` n `51` status `ready` deltaP `17.0854` edge `0.672` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2336` n `54` status `ready` deltaP `18.9307` edge `0.0127` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2336` n `54` status `ready` deltaP `18.9307` edge `0.0127` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8077` n `58` status `ready` deltaP `11.9967` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
