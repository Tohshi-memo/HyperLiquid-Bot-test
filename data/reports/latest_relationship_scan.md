# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T23:52:31.958780+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11120`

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

- `news_risk_high->unknown_24h` score `715.2745` n `47` status `ready` deltaP `3.6458` edge `59.5819` maxDD `0.0`
- `risk_on_high->unknown_24h` score `653.8753` n `54` status `ready` deltaP `3.6458` edge `54.4653` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `653.8753` n `54` status `ready` deltaP `3.6458` edge `54.4653` maxDD `0.0`
- `market_context_high->unknown_24h` score `521.2261` n `235` status `ready` deltaP `3.6458` edge `43.4112` maxDD `0.0`
- `risk_on_high->unknown_4h` score `228.3348` n `54` status `ready` deltaP `5.6402` edge `18.9903` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `228.3348` n `54` status `ready` deltaP `5.6402` edge `18.9903` maxDD `0.0`
- `market_context_high->unknown_4h` score `141.5139` n `245` status `ready` deltaP `1.5586` edge `11.7997` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `79.44` n `54` status `ready` deltaP `5.6402` edge `6.5824` maxDD `0.0`
- `risk_on_high->unknown_1h` score `47.8068` n `54` status `ready` deltaP `-7.7401` edge `4.0625` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.8068` n `54` status `ready` deltaP `-7.7401` edge `4.0625` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `43.2991` n `54` status `ready` deltaP `-4.0364` edge `3.6567` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `35.6821` n `245` status `ready` deltaP `0.1662` edge `2.9994` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.9247` n `47` status `ready` deltaP `48.0016` edge `0.4336` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4729` n `54` status `ready` deltaP `65.2777` edge `0.1175` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4729` n `54` status `ready` deltaP `65.2777` edge `0.1175` maxDD `-0.0622`
- `news_risk_high->crypto_major_24h` score `5.476` n `47` status `ready` deltaP `22.0782` edge `0.8615` maxDD `-19.5308`
- `news_risk_high->metal_24h` score `5.0299` n `47` status `ready` deltaP `41.445` edge `0.1656` maxDD `-0.1525`
- `risk_on_high->fx_4h` score `1.3907` n `54` status `ready` deltaP `20.7599` edge `0.0136` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3907` n `54` status `ready` deltaP `20.7599` edge `0.0136` maxDD `-0.2218`
- `news_risk_high->index_24h` score `1.0551` n `47` status `ready` deltaP `20.464` edge `0.0296` maxDD `-1.2479`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
