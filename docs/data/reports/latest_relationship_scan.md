# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T17:07:31.375070+00:00`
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

- `risk_on_high->unknown_24h` score `407.7166` n `54` status `ready` deltaP `0.8681` edge `33.9706` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `407.7166` n `54` status `ready` deltaP `0.8681` edge `33.9706` maxDD `0.0`
- `news_risk_high->unknown_24h` score `401.809` n `74` status `ready` deltaP `0.8681` edge `33.4783` maxDD `0.0`
- `market_context_high->unknown_24h` score `290.4322` n `237` status `ready` deltaP `0.8681` edge `24.1969` maxDD `0.0`
- `risk_on_high->unknown_4h` score `103.6224` n `54` status `ready` deltaP `7.4695` edge `8.5854` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `103.6224` n `54` status `ready` deltaP `7.4695` edge `8.5854` maxDD `0.0`
- `market_context_high->unknown_4h` score `71.08` n `252` status `ready` deltaP `3.1044` edge `5.9199` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `37.302` n `83` status `ready` deltaP `-5.6543` edge `3.1738` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.5148` n `54` status `ready` deltaP `46.0069` edge `0.0828` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.5148` n `54` status `ready` deltaP `46.0069` edge `0.0828` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.3683` n `74` status `ready` deltaP `34.0184` edge `0.095` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8094` n `74` status `ready` deltaP `25.0891` edge `0.293` maxDD `-3.596`
- `risk_on_high->unknown_1h` score `1.7143` n `54` status `ready` deltaP `-4.8957` edge `0.2025` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `1.7143` n `54` status `ready` deltaP `-4.8957` edge `0.2025` maxDD `-1.1601`
- `risk_on_high->fx_4h` score `0.9697` n `54` status `ready` deltaP `16.1868` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9697` n `54` status `ready` deltaP `16.1868` edge `0.009` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9211` n `74` status `ready` deltaP `10.5387` edge `0.2779` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7674` n `83` status `ready` deltaP `14.4854` edge `0.0116` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5503` n `83` status `ready` deltaP `12.0662` edge `0.0137` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1777` n `83` status `ready` deltaP `7.5247` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
