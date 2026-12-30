# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T21:07:41.955596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12989`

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

- `risk_on_high->unknown_24h` score `415.8106` n `54` status `ready` deltaP `0.8681` edge `34.6451` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `415.8106` n `54` status `ready` deltaP `0.8681` edge `34.6451` maxDD `0.0`
- `news_risk_high->unknown_24h` score `409.903` n `74` status `ready` deltaP `0.8681` edge `34.1528` maxDD `0.0`
- `market_context_high->unknown_24h` score `280.231` n `237` status `ready` deltaP `0.8681` edge `23.3468` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.0552` n `54` status `ready` deltaP `7.4695` edge `8.2048` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.0552` n `54` status `ready` deltaP `7.4695` edge `8.2048` maxDD `0.0`
- `market_context_high->unknown_4h` score `78.7512` n `241` status `ready` deltaP `2.9052` edge `6.5605` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.2968` n `83` status `ready` deltaP `-5.6543` edge `3.0067` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.7862` n `54` status `ready` deltaP `48.7847` edge `0.0869` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.7862` n `54` status `ready` deltaP `48.7847` edge `0.0869` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8293` n `74` status `ready` deltaP `36.7961` edge `0.1149` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8632` n `74` status `ready` deltaP `25.0891` edge `0.2999` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.6505` n `74` status `ready` deltaP `13.3164` edge `0.3529` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0279` n `83` status `ready` deltaP `16.4671` edge `0.0201` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6087` n `83` status `ready` deltaP `12.9644` edge `0.0152` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2365` n `83` status `ready` deltaP `3.775` edge `0.0931` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.2275` n `83` status `ready` deltaP `5.1295` edge `0.0798` maxDD `-5.2699`
- `news_risk_high->fx_1h` score `0.2252` n `83` status `ready` deltaP `8.4229` edge `0.0003` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
