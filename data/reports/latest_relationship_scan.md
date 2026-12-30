# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T18:22:35.785742+00:00`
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

- `risk_on_high->unknown_24h` score `410.5222` n `54` status `ready` deltaP `0.8681` edge `34.2044` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `410.5222` n `54` status `ready` deltaP `0.8681` edge `34.2044` maxDD `0.0`
- `news_risk_high->unknown_24h` score `404.6146` n `74` status `ready` deltaP `0.8681` edge `33.7121` maxDD `0.0`
- `market_context_high->unknown_24h` score `282.3958` n `238` status `ready` deltaP `0.8681` edge `23.5272` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.114` n `54` status `ready` deltaP `7.4695` edge `8.2097` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.114` n `54` status `ready` deltaP `7.4695` edge `8.2097` maxDD `0.0`
- `market_context_high->unknown_4h` score `73.3075` n `248` status `ready` deltaP `3.034` edge `6.106` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3268` n `83` status `ready` deltaP `-5.6543` edge `3.0092` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.5987` n `54` status `ready` deltaP `46.875` edge `0.084` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.5987` n `54` status `ready` deltaP `46.875` edge `0.084` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.5374` n `74` status `ready` deltaP `34.8864` edge `0.1033` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8281` n `74` status `ready` deltaP `25.0891` edge `0.2954` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.2119` n `74` status `ready` deltaP `11.4067` edge `0.3094` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9453` n `54` status `ready` deltaP `15.8819` edge `0.009` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8716` n `83` status `ready` deltaP `15.2476` edge `0.0152` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5923` n `83` status `ready` deltaP `12.665` edge `0.0151` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1614` n `83` status `ready` deltaP `7.2253` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0872` n `83` status `ready` deltaP `4.2313` edge `0.0741` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `0.0866` n `83` status `ready` deltaP `3.0265` edge `0.0856` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
