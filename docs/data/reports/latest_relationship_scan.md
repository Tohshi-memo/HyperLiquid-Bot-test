# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T19:52:35.931997+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13121`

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

- `risk_on_high->unknown_24h` score `413.5366` n `54` status `ready` deltaP `0.8681` edge `34.4556` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `413.5366` n `54` status `ready` deltaP `0.8681` edge `34.4556` maxDD `0.0`
- `news_risk_high->unknown_24h` score `407.629` n `74` status `ready` deltaP `0.8681` edge `33.9633` maxDD `0.0`
- `market_context_high->unknown_24h` score `278.1154` n `238` status `ready` deltaP `0.8681` edge `23.1705` maxDD `0.0`
- `risk_on_high->unknown_4h` score `96.7032` n `54` status `ready` deltaP `7.4695` edge `8.0088` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.7032` n `54` status `ready` deltaP `7.4695` edge `8.0088` maxDD `0.0`
- `market_context_high->unknown_4h` score `83.0127` n `242` status `ready` deltaP `2.924` edge `6.9155` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.1588` n `83` status `ready` deltaP `-5.6543` edge `2.9952` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.7012` n `54` status `ready` deltaP `47.9166` edge `0.0856` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.7012` n `54` status `ready` deltaP `47.9166` edge `0.0856` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.6939` n `74` status `ready` deltaP `35.9281` edge `0.1094` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8508` n `74` status `ready` deltaP `25.0891` edge `0.2983` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.4814` n `74` status `ready` deltaP `12.4484` edge `0.337` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.988` n `83` status `ready` deltaP `16.1622` edge `0.0188` maxDD `-0.5375`
- `risk_on_high->fx_4h` score `0.9855` n `54` status `ready` deltaP `16.3392` edge `0.0093` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9855` n `54` status `ready` deltaP `16.3392` edge `0.0093` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.5884` n `83` status `ready` deltaP `12.665` edge `0.0146` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2377` n `83` status `ready` deltaP `3.775` edge `0.0932` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.2335` n `83` status `ready` deltaP `5.1295` edge `0.0803` maxDD `-5.2699`
- `news_risk_high->fx_1h` score `0.1855` n `83` status `ready` deltaP `7.6744` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
