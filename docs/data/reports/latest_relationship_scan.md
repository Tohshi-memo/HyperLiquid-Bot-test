# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T12:37:32.486136+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12360`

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

- `news_risk_high->unknown_24h` score `609.656` n `74` status `ready` deltaP `2.0797` edge `50.7908` maxDD `0.0`
- `market_context_high->unknown_24h` score `578.4833` n `132` status `ready` deltaP `1.3221` edge `48.2025` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `127.0281` n `58` status `ready` deltaP `10.0457` edge `10.5187` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `127.0281` n `58` status `ready` deltaP `10.0457` edge `10.5187` maxDD `0.0`
- `market_context_high->unknown_4h` score `66.4265` n `212` status `ready` deltaP `5.8004` edge `5.5058` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9792` n `74` status `ready` deltaP `18.1229` edge `0.004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7115` n `74` status `ready` deltaP `22.1532` edge `-0.0473` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5167` n `74` status `ready` deltaP `10.212` edge `0.0008` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4998` n `74` status `ready` deltaP `14.9224` edge `0.0001` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1508` n `74` status `ready` deltaP `6.4695` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.05` n `58` status `ready` deltaP `9.051` edge `-0.0005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.05` n `58` status `ready` deltaP `9.051` edge `-0.0005` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `-0.0791` n `74` status `ready` deltaP `12.2909` edge `0.1362` maxDD `-3.596`
- `market_context_high->fx_24h` score `-0.1214` n `132` status `ready` deltaP `11.3164` edge `0.0192` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.2161` n `58` status `ready` deltaP `2.8495` edge `0.0007` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2161` n `58` status `ready` deltaP `2.8495` edge `0.0007` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2352` n `223` status `ready` deltaP `6.5029` edge `-0.0002` maxDD `-0.8642`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.34` n `223` status `ready` deltaP `3.2129` edge `-0.0006` maxDD `-0.486`
- `news_risk_high->crypto_alt_1h` score `-0.3521` n `74` status `ready` deltaP `4.2038` edge `0.0254` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
