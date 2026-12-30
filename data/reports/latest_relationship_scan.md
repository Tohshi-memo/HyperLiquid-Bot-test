# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T16:08:02.019510+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `405.457` n `54` status `ready` deltaP `0.8681` edge `33.7823` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `405.457` n `54` status `ready` deltaP `0.8681` edge `33.7823` maxDD `0.0`
- `news_risk_high->unknown_24h` score `399.5494` n `74` status `ready` deltaP `0.8681` edge `33.29` maxDD `0.0`
- `market_context_high->unknown_24h` score `310.3918` n `233` status `ready` deltaP `0.8681` edge `25.8602` maxDD `0.0`
- `risk_on_high->unknown_4h` score `106.662` n `54` status `ready` deltaP `7.4695` edge `8.8387` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `106.662` n `54` status `ready` deltaP `7.4695` edge `8.8387` maxDD `0.0`
- `market_context_high->unknown_4h` score `74.1196` n `252` status `ready` deltaP `3.1044` edge `6.1732` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `40.4244` n `83` status `ready` deltaP `-5.5046` edge `3.433` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `4.8367` n `54` status `ready` deltaP `-4.746` edge `0.4617` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `4.8367` n `54` status `ready` deltaP `-4.746` edge `0.4617` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `4.4425` n `54` status `ready` deltaP `45.3125` edge `0.0814` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.4425` n `54` status `ready` deltaP `45.3125` edge `0.0814` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.2132` n `74` status `ready` deltaP `33.3239` edge `0.0867` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.779` n `74` status `ready` deltaP `25.0891` edge `0.2891` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0087` n `54` status `ready` deltaP `16.6441` edge `0.0092` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0087` n `54` status `ready` deltaP `16.6441` edge `0.0092` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7324` n `83` status `ready` deltaP `14.3329` edge `0.0097` maxDD `-0.5375`
- `news_risk_high->equity_24h` score `0.6673` n `74` status `ready` deltaP `9.8442` edge `0.25` maxDD `-8.4057`
- `news_risk_high->metal_1h` score `0.5136` n `83` status `ready` deltaP `11.6171` edge `0.012` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1528` n `83` status `ready` deltaP `7.0756` edge `0.0` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
