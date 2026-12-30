# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T00:23:11.806620+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12756`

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

- `news_risk_high->unknown_24h` score `385.0317` n `74` status `ready` deltaP `0.8666` edge `32.0802` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.6229` n `227` status `ready` deltaP `0.8666` edge `27.7128` maxDD `0.0`
- `risk_on_high->unknown_24h` score `294.0369` n `58` status `ready` deltaP `0.8666` edge `24.4973` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `294.0369` n `58` status `ready` deltaP `0.8666` edge `24.4973` maxDD `0.0`
- `risk_on_high->unknown_4h` score `104.0474` n `58` status `ready` deltaP `7.622` edge `8.6198` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `104.0474` n `58` status `ready` deltaP `7.622` edge `8.6198` maxDD `0.0`
- `market_context_high->unknown_4h` score `92.4401` n `260` status `ready` deltaP `3.3912` edge `7.698` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.0239` n `74` status `ready` deltaP `-6.8012` edge `1.7416` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2714` n `58` status `ready` deltaP `35.5913` edge `0.0565` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2714` n `58` status `ready` deltaP `35.5913` edge `0.0565` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6462` n `74` status `ready` deltaP `25.1159` edge `0.2719` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9838` n `74` status `ready` deltaP `20.0272` edge `0.0064` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8681` n `74` status `ready` deltaP `16.5087` edge `0.0055` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.846` n `74` status `ready` deltaP `22.4998` edge `-0.0384` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.7407` n `74` status `ready` deltaP `12.7569` edge `0.0025` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3645` n `58` status `ready` deltaP `14.1558` edge `0.0058` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3645` n `58` status `ready` deltaP `14.1558` edge `0.0058` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1648` n `74` status `ready` deltaP `6.7689` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0705` n `58` status `ready` deltaP `5.3944` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0705` n `58` status `ready` deltaP `5.3944` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
