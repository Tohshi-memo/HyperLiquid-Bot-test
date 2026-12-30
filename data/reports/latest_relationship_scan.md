# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T09:37:49.539729+00:00`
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

- `risk_on_high->unknown_24h` score `392.6446` n `54` status `ready` deltaP `0.8681` edge `32.7146` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `392.6446` n `54` status `ready` deltaP `0.8681` edge `32.7146` maxDD `0.0`
- `news_risk_high->unknown_24h` score `386.737` n `74` status `ready` deltaP `0.8681` edge `32.2223` maxDD `0.0`
- `market_context_high->unknown_24h` score `383.4226` n `219` status `ready` deltaP `0.8681` edge `31.9461` maxDD `0.0`
- `risk_on_high->unknown_4h` score `83.1456` n `54` status `ready` deltaP `7.4695` edge `6.879` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `83.1456` n `54` status `ready` deltaP `7.4695` edge `6.879` maxDD `0.0`
- `market_context_high->unknown_4h` score `46.7803` n `254` status `ready` deltaP `3.1388` edge `3.8947` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `28.3139` n `83` status `ready` deltaP `-4.9058` edge `2.4198` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.146` n `54` status `ready` deltaP `42.8819` edge `0.0729` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.146` n `54` status `ready` deltaP `42.8819` edge `0.0729` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.1776` n `74` status `ready` deltaP `28.81` edge `0.0305` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6214` n `74` status `ready` deltaP `25.0891` edge `0.2689` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.178` n `54` status `ready` deltaP `18.6258` edge `0.0101` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7337` n `82` status `ready` deltaP `14.6342` edge `0.0068` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.4911` n `83` status `ready` deltaP `11.168` edge `0.0121` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.275` n `83` status `ready` deltaP `9.3211` edge `0.0007` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.215` n `82` status `ready` deltaP `13.5671` edge `-0.0008` maxDD `-0.6336`
- `news_risk_high->crypto_major_1h` score `0.0213` n `83` status `ready` deltaP `3.9319` edge `0.0706` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0141` n `83` status `ready` deltaP `2.278` edge `0.0822` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
