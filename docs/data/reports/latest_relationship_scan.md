# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T21:22:35.231762+00:00`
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

- `risk_on_high->unknown_24h` score `416.2534` n `54` status `ready` deltaP `0.8681` edge `34.682` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `416.2534` n `54` status `ready` deltaP `0.8681` edge `34.682` maxDD `0.0`
- `news_risk_high->unknown_24h` score `410.3458` n `74` status `ready` deltaP `0.8681` edge `34.1897` maxDD `0.0`
- `market_context_high->unknown_24h` score `284.9506` n `236` status `ready` deltaP `0.8681` edge `23.7401` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.8964` n `54` status `ready` deltaP `7.4695` edge `8.2749` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.8964` n `54` status `ready` deltaP `7.4695` edge `8.2749` maxDD `0.0`
- `market_context_high->unknown_4h` score `77.3028` n `241` status `ready` deltaP `2.9052` edge `6.4398` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.2236` n `83` status `ready` deltaP `-5.6543` edge `3.0006` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.8037` n `54` status `ready` deltaP `48.9583` edge `0.0872` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.8037` n `54` status `ready` deltaP `48.9583` edge `0.0872` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.8564` n `74` status `ready` deltaP `36.9697` edge `0.116` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8617` n `74` status `ready` deltaP `25.0891` edge `0.2997` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.6798` n `74` status `ready` deltaP `13.49` edge `0.3555` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `1.0291` n `83` status `ready` deltaP `16.4671` edge `0.0202` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9989` n `54` status `ready` deltaP `16.4916` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.6188` n `83` status `ready` deltaP `13.1141` edge `0.0155` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2377` n `83` status `ready` deltaP `3.775` edge `0.0932` maxDD `-3.8849`
- `news_risk_high->fx_1h` score `0.233` n `83` status `ready` deltaP `8.5726` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.2275` n `83` status `ready` deltaP `5.1295` edge `0.0798` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
