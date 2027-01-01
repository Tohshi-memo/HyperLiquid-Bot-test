# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T23:37:35.249958+00:00`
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

- `news_risk_high->unknown_24h` score `709.6597` n `48` status `ready` deltaP `3.6458` edge `59.114` maxDD `0.0`
- `risk_on_high->unknown_24h` score `651.6049` n `54` status `ready` deltaP `3.6458` edge `54.2761` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `651.6049` n `54` status `ready` deltaP `3.6458` edge `54.2761` maxDD `0.0`
- `market_context_high->unknown_24h` score `518.9557` n `235` status `ready` deltaP `3.6458` edge `43.222` maxDD `0.0`
- `risk_on_high->unknown_4h` score `225.9768` n `54` status `ready` deltaP `5.6402` edge `18.7938` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `225.9768` n `54` status `ready` deltaP `5.6402` edge `18.7938` maxDD `0.0`
- `market_context_high->unknown_4h` score `139.1559` n `245` status `ready` deltaP `1.5586` edge `11.6032` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `98.4228` n `55` status `ready` deltaP `5.6402` edge `8.1643` maxDD `0.0`
- `risk_on_high->unknown_1h` score `47.8368` n `54` status `ready` deltaP `-7.7401` edge `4.065` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.8368` n `54` status `ready` deltaP `-7.7401` edge `4.065` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `41.4894` n `55` status `ready` deltaP `-3.7671` edge `3.5041` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `35.7121` n `245` status `ready` deltaP `0.1662` edge `3.0019` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.8303` n `48` status `ready` deltaP `47.9166` edge `0.4263` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4729` n `54` status `ready` deltaP `65.2777` edge `0.1175` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4729` n `54` status `ready` deltaP `65.2777` edge `0.1175` maxDD `-0.0622`
- `news_risk_high->crypto_major_24h` score `4.9033` n `48` status `ready` deltaP `20.6598` edge `0.8185` maxDD `-20.8745`
- `news_risk_high->metal_24h` score `4.7583` n `48` status `ready` deltaP `39.5833` edge `0.1599` maxDD `-0.1812`
- `risk_on_high->fx_4h` score `1.3785` n `54` status `ready` deltaP `20.6075` edge `0.0136` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3785` n `54` status `ready` deltaP `20.6075` edge `0.0136` maxDD `-0.2218`
- `news_risk_high->index_24h` score `0.926` n `48` status `ready` deltaP `19.4445` edge `0.0298` maxDD `-1.2479`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
