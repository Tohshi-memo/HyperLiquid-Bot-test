# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T07:22:33.113112+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12846`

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

- `risk_on_high->unknown_24h` score `389.5318` n `54` status `ready` deltaP `0.8681` edge `32.4552` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.5318` n `54` status `ready` deltaP `0.8681` edge `32.4552` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.6242` n `74` status `ready` deltaP `0.8681` edge `31.9629` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.3098` n `219` status `ready` deltaP `0.8681` edge `31.6867` maxDD `0.0`
- `risk_on_high->unknown_4h` score `90.5388` n `54` status `ready` deltaP `7.4695` edge `7.4951` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `90.5388` n `54` status `ready` deltaP `7.4695` edge `7.4951` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.1735` n `254` status `ready` deltaP `3.1388` edge `4.5108` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `29.7275` n `83` status `ready` deltaP `-5.0555` edge `2.5386` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0581` n `54` status `ready` deltaP `42.1875` edge `0.0702` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0581` n `54` status `ready` deltaP `42.1875` edge `0.0702` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.7658` n `74` status `ready` deltaP `27.2475` edge `0.0066` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.591` n `74` status `ready` deltaP `25.0891` edge `0.265` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1294` n `54` status `ready` deltaP `18.1685` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1294` n `54` status `ready` deltaP `18.1685` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.9448` n `74` status `ready` deltaP `19.5699` edge `0.0062` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7397` n `74` status `ready` deltaP `15.5941` edge `0.0009` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.4046` n `83` status `ready` deltaP `9.8207` edge `0.01` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.24` n `83` status `ready` deltaP `8.7223` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `-0.0063` n `83` status `ready` deltaP `3.7822` edge `0.0693` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0141` n `83` status `ready` deltaP `2.1283` edge `0.0832` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
