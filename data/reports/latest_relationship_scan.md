# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T22:07:29.750170+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13004`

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

- `news_risk_high->unknown_24h` score `383.8917` n `74` status `ready` deltaP `0.8666` edge `31.9852` maxDD `0.0`
- `market_context_high->unknown_24h` score `331.4829` n `227` status `ready` deltaP `0.8666` edge `27.6178` maxDD `0.0`
- `risk_on_high->unknown_24h` score `292.8969` n `58` status `ready` deltaP `0.8666` edge `24.4023` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `292.8969` n `58` status `ready` deltaP `0.8666` edge `24.4023` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.2182` n `251` status `ready` deltaP `3.9773` edge `8.5006` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.0104` n `58` status `ready` deltaP `7.1646` edge `7.9531` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.0104` n `58` status `ready` deltaP `7.1646` edge `7.9531` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.4863` n `74` status `ready` deltaP `-7.1006` edge `1.6988` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2486` n `58` status `ready` deltaP `35.5913` edge `0.0546` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2486` n `58` status `ready` deltaP `35.5913` edge `0.0546` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7071` n `74` status `ready` deltaP `25.1159` edge `0.2797` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9838` n `74` status `ready` deltaP `20.0272` edge `0.0064` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.879` n `74` status `ready` deltaP `16.6611` edge `0.0054` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7527` n `74` status `ready` deltaP `12.9066` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.6049` n `74` status `ready` deltaP `20.9401` edge `-0.0481` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.3645` n `58` status `ready` deltaP `14.1558` edge `0.0058` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3645` n `58` status `ready` deltaP `14.1558` edge `0.0058` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0627` n `58` status `ready` deltaP `5.5441` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0627` n `58` status `ready` deltaP `5.5441` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
