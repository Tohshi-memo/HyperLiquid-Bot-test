# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T18:52:51.773414+00:00`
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

- `risk_on_high->unknown_24h` score `411.5674` n `54` status `ready` deltaP `0.8681` edge `34.2915` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `411.5674` n `54` status `ready` deltaP `0.8681` edge `34.2915` maxDD `0.0`
- `news_risk_high->unknown_24h` score `405.6598` n `74` status `ready` deltaP `0.8681` edge `33.7992` maxDD `0.0`
- `market_context_high->unknown_24h` score `280.9114` n `238` status `ready` deltaP `0.8681` edge `23.4035` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.9088` n `54` status `ready` deltaP `7.4695` edge `8.1926` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.9088` n `54` status `ready` deltaP `7.4695` edge `8.1926` maxDD `0.0`
- `market_context_high->unknown_4h` score `77.0499` n `246` status `ready` deltaP `2.998` edge `6.4181` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.3712` n `83` status `ready` deltaP `-5.6543` edge `3.0129` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.6324` n `54` status `ready` deltaP `47.2222` edge `0.0845` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.6324` n `54` status `ready` deltaP `47.2222` edge `0.0845` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.5927` n `74` status `ready` deltaP `35.2336` edge `0.1056` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8367` n `74` status `ready` deltaP `25.0891` edge `0.2965` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.3165` n `74` status `ready` deltaP `11.7539` edge `0.3205` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9709` n `54` status `ready` deltaP `16.1868` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9709` n `54` status `ready` deltaP `16.1868` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9116` n `83` status `ready` deltaP `15.5525` edge `0.0165` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.583` n `83` status `ready` deltaP `12.5153` edge `0.0149` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1691` n `83` status `ready` deltaP `7.375` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.1489` n `83` status `ready` deltaP `3.3259` edge `0.0888` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.1448` n `83` status `ready` deltaP `4.5307` edge `0.0769` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
