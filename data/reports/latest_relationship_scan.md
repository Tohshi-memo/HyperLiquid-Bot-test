# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T07:07:31.966340+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12517`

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

- `market_context_high->unknown_24h` score `465.3319` n `200` status `ready` deltaP `0.8636` edge `38.7719` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.7959` n `74` status `ready` deltaP `0.8636` edge `35.8939` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.8011` n `58` status `ready` deltaP `0.8636` edge `28.311` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.8011` n `58` status `ready` deltaP `0.8636` edge `28.311` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.9584` n `233` status `ready` deltaP `6.7644` edge `11.0437` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.4922` n `58` status `ready` deltaP `10.1979` edge `8.1397` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.4922` n `58` status `ready` deltaP `10.1979` edge `8.1397` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8549` n `74` status `ready` deltaP `-6.0527` edge `0.8892` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.119` n `58` status `ready` deltaP `35.0813` edge `0.0472` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.119` n `58` status `ready` deltaP `35.0813` edge `0.0472` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.8775` n `74` status `ready` deltaP `24.8237` edge `0.3035` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8341` n `74` status `ready` deltaP `18.5754` edge `0.0036` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6461` n `74` status `ready` deltaP `11.709` edge `0.0016` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4425` n `74` status `ready` deltaP `13.7089` edge `-0.0113` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.4113` n `74` status `ready` deltaP `18.5805` edge `-0.0485` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.3497` n `200` status `ready` deltaP `16.6503` edge `0.0229` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2672` n `58` status `ready` deltaP `12.704` edge `0.003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2672` n `58` status `ready` deltaP `12.704` edge `0.003` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0059` n `74` status `ready` deltaP `4.3737` edge `-0.0048` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.132` n `58` status `ready` deltaP `4.3465` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
