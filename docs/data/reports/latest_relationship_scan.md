# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T00:22:30.147070+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11093`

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

- `news_risk_high->unknown_24h` score `730.0585` n `45` status `ready` deltaP `3.6458` edge `60.8139` maxDD `0.0`
- `risk_on_high->unknown_24h` score `658.1425` n `54` status `ready` deltaP `3.6458` edge `54.8209` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `658.1425` n `54` status `ready` deltaP `3.6458` edge `54.8209` maxDD `0.0`
- `market_context_high->unknown_24h` score `525.4933` n `235` status `ready` deltaP `3.6458` edge `43.7668` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.6496` n `54` status `ready` deltaP `5.6402` edge `19.1832` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.6496` n `54` status `ready` deltaP `5.6402` edge `19.1832` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8287` n `245` status `ready` deltaP `1.5586` edge `11.9926` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `66.9672` n `52` status `ready` deltaP `5.6402` edge `5.543` maxDD `0.0`
- `news_risk_high->unknown_1h` score `48.3511` n `52` status `ready` deltaP `-4.6062` edge `4.0815` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `47.6964` n `54` status `ready` deltaP `-7.7401` edge `4.0533` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.6964` n `54` status `ready` deltaP `-7.7401` edge `4.0533` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.5717` n `245` status `ready` deltaP `0.1662` edge `2.9902` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `9.1054` n `45` status `ready` deltaP `48.1598` edge `0.4476` maxDD `-0.1239`
- `news_risk_high->crypto_major_24h` score `6.7058` n `45` status `ready` deltaP `25.1042` edge `0.9564` maxDD `-16.7901`
- `risk_on_high->fx_24h` score `6.5019` n `54` status `ready` deltaP `65.625` edge `0.1176` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5019` n `54` status `ready` deltaP `65.625` edge `0.1176` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.6068` n `45` status `ready` deltaP `45.4166` edge `0.1781` maxDD `-0.0915`
- `risk_on_high->fx_4h` score `1.4175` n `54` status `ready` deltaP `21.0648` edge `0.0138` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4175` n `54` status `ready` deltaP `21.0648` edge `0.0138` maxDD `-0.2218`
- `news_risk_high->index_24h` score `1.3279` n `45` status `ready` deltaP `22.6389` edge `0.0295` maxDD `-1.2479`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
