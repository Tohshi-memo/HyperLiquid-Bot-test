# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T01:22:58.135690+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12734`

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

- `news_risk_high->unknown_24h` score `384.9417` n `74` status `ready` deltaP `0.8666` edge `32.0727` maxDD `0.0`
- `market_context_high->unknown_24h` score `338.4801` n `226` status `ready` deltaP `0.8666` edge `28.2009` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.9469` n `58` status `ready` deltaP `0.8666` edge `24.4898` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.9469` n `58` status `ready` deltaP `0.8666` edge `24.4898` maxDD `0.0`
- `risk_on_high->unknown_4h` score `104.1364` n `58` status `ready` deltaP `7.7744` edge `8.6262` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `104.1364` n `58` status `ready` deltaP `7.7744` edge `8.6262` maxDD `0.0`
- `market_context_high->unknown_4h` score `90.6812` n `261` status `ready` deltaP `3.5598` edge `7.5503` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `20.1019` n `74` status `ready` deltaP `-6.8012` edge `1.7481` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2762` n `58` status `ready` deltaP `35.5913` edge `0.0569` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2762` n `58` status `ready` deltaP `35.5913` edge `0.0569` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6228` n `74` status `ready` deltaP `25.1159` edge `0.2689` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.9639` n `74` status `ready` deltaP `23.1931` edge `-0.0332` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9314` n `74` status `ready` deltaP `19.4174` edge `0.0061` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8353` n `74` status `ready` deltaP `16.2038` edge `0.0048` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7383` n `74` status `ready` deltaP `12.7569` edge `0.0023` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3305` n `58` status `ready` deltaP `13.546` edge `0.0055` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3305` n `58` status `ready` deltaP `13.546` edge `0.0055` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1656` n `74` status `ready` deltaP `6.7689` edge `-0.0003` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.072` n `58` status `ready` deltaP `5.3944` edge `0.0022` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.072` n `58` status `ready` deltaP `5.3944` edge `0.0022` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
