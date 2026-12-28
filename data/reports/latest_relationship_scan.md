# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T12:22:30.535837+00:00`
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

- `news_risk_high->unknown_24h` score `618.0944` n `74` status `ready` deltaP `2.0797` edge `51.494` maxDD `0.0`
- `market_context_high->unknown_24h` score `560.3328` n `131` status `ready` deltaP `1.3163` edge `46.69` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `132.8361` n `58` status `ready` deltaP `10.0457` edge `11.0027` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `132.8361` n `58` status `ready` deltaP `10.0457` edge `11.0027` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.2476` n `211` status `ready` deltaP `5.7803` edge `4.6577` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9804` n `74` status `ready` deltaP `18.1229` edge `0.0041` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7127` n `74` status `ready` deltaP `22.1532` edge `-0.0472` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5167` n `74` status `ready` deltaP `10.212` edge `0.0008` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4876` n `74` status `ready` deltaP `14.7702` edge `0.0001` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1508` n `74` status `ready` deltaP `6.4695` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.042` n `58` status `ready` deltaP `8.8988` edge `-0.0005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.042` n `58` status `ready` deltaP `8.8988` edge `-0.0005` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `-0.1045` n `74` status `ready` deltaP `12.1176` edge `0.1341` maxDD `-3.596`
- `market_context_high->fx_24h` score `-0.147` n `131` status `ready` deltaP `11.0562` edge `0.0188` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.2161` n `58` status `ready` deltaP `2.8495` edge `0.0007` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2161` n `58` status `ready` deltaP `2.8495` edge `0.0007` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2213` n `222` status `ready` deltaP `6.7554` edge `-0.0001` maxDD `-0.8642`
- `news_risk_high->index_1h` score `-0.3302` n `74` status `ready` deltaP `-2.2536` edge `-0.0001` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.3412` n `74` status `ready` deltaP `4.3535` edge `0.0258` maxDD `-3.8849`
- `market_context_high->fx_1h` score `-0.3508` n `222` status `ready` deltaP `3.0048` edge `-0.0006` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
