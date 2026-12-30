# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T00:07:59.679351+00:00`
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

- `news_risk_high->unknown_24h` score `384.9957` n `74` status `ready` deltaP `0.8666` edge `32.0772` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.5869` n `227` status `ready` deltaP `0.8666` edge `27.7098` maxDD `0.0`
- `risk_on_high->unknown_24h` score `294.0009` n `58` status `ready` deltaP `0.8666` edge `24.4943` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `294.0009` n `58` status `ready` deltaP `0.8666` edge `24.4943` maxDD `0.0`
- `risk_on_high->unknown_4h` score `104.0268` n `58` status `ready` deltaP `7.4695` edge `8.6191` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `104.0268` n `58` status `ready` deltaP `7.4695` edge `8.6191` maxDD `0.0`
- `market_context_high->unknown_4h` score `94.4239` n `259` status `ready` deltaP `3.6085` edge `7.8577` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.0287` n `74` status `ready` deltaP `-6.8012` edge `1.742` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2702` n `58` status `ready` deltaP `35.5913` edge `0.0564` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2702` n `58` status `ready` deltaP `35.5913` edge `0.0564` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6525` n `74` status `ready` deltaP `25.1159` edge `0.2727` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.996` n `74` status `ready` deltaP `20.1796` edge `0.0064` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8802` n `74` status `ready` deltaP `16.6611` edge `0.0055` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8178` n `74` status `ready` deltaP `22.3265` edge `-0.0396` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.7407` n `74` status `ready` deltaP `12.7569` edge `0.0025` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3725` n `58` status `ready` deltaP `14.3082` edge `0.0058` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3725` n `58` status `ready` deltaP `14.3082` edge `0.0058` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1563` n `74` status `ready` deltaP `6.6192` edge `-0.0005` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0705` n `58` status `ready` deltaP `5.3944` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0705` n `58` status `ready` deltaP `5.3944` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
