# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T23:39:36.118643+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12279`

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

- `market_context_high->unknown_24h` score `550.0952` n `170` status `ready` deltaP `0.8651` edge `45.8355` maxDD `0.0`
- `risk_on_high->unknown_24h` score `522.4544` n `50` status `ready` deltaP `0.8651` edge `43.5321` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `522.4544` n `50` status `ready` deltaP `0.8651` edge `43.5321` maxDD `0.0`
- `news_risk_high->unknown_24h` score `495.9044` n `74` status `ready` deltaP `0.8651` edge `41.3196` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.6338` n `233` status `ready` deltaP `5.2423` edge `11.0268` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.1677` n `58` status `ready` deltaP `8.6758` edge `8.1228` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.1677` n `58` status `ready` deltaP `8.6758` edge `8.1228` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8933` n `74` status `ready` deltaP `-5.7533` edge `0.8904` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.354` n `50` status `ready` deltaP `37.3287` edge `0.0518` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.354` n `50` status `ready` deltaP `37.3287` edge `0.0518` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.2486` n `74` status `ready` deltaP `19.7793` edge `0.2565` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9696` n `74` status `ready` deltaP `18.1229` edge `0.0032` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8814` n `74` status `ready` deltaP `22.2669` edge `-0.0339` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.5947` n `170` status `ready` deltaP `18.8581` edge `0.0286` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.5539` n `74` status `ready` deltaP `10.6611` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4912` n `74` status `ready` deltaP `14.7702` edge `0.0004` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1282` n `74` status `ready` deltaP `6.1701` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1919` n `58` status `ready` deltaP `3.2986` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
