# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T07:22:51.386943+00:00`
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

- `market_context_high->unknown_24h` score `458.4835` n `201` status `ready` deltaP `0.8636` edge `38.2012` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.7215` n `74` status `ready` deltaP `0.8636` edge `35.8877` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.7267` n `58` status `ready` deltaP `0.8636` edge `28.3048` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.7267` n `58` status `ready` deltaP `0.8636` edge `28.3048` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.9452` n `233` status `ready` deltaP `6.7644` edge `11.0426` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.479` n `58` status `ready` deltaP `10.1979` edge `8.1386` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.479` n `58` status `ready` deltaP `10.1979` edge `8.1386` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.3033` n `74` status `ready` deltaP `-6.0527` edge `1.2599` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1202` n `58` status `ready` deltaP `35.0813` edge `0.0473` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1202` n `58` status `ready` deltaP `35.0813` edge `0.0473` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.8959` n `74` status `ready` deltaP `24.9965` edge `0.3047` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8486` n `74` status `ready` deltaP `18.7276` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6593` n `74` status `ready` deltaP `11.8587` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4243` n `74` status `ready` deltaP `13.5567` edge `-0.0118` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.3831` n `74` status `ready` deltaP `18.4077` edge `-0.0497` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.3149` n `201` status `ready` deltaP `16.3045` edge `0.0223` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2767` n `58` status `ready` deltaP `12.8562` edge `0.0032` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2767` n `58` status `ready` deltaP `12.8562` edge `0.0032` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0036` n `74` status `ready` deltaP `4.3737` edge `-0.0051` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1234` n `58` status `ready` deltaP `4.4962` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
