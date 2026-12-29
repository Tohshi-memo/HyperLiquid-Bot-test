# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T22:37:33.055545+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12876`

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

- `news_risk_high->unknown_24h` score `384.8085` n `74` status `ready` deltaP `0.8666` edge `32.0616` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.3997` n `227` status `ready` deltaP `0.8666` edge `27.6942` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.8137` n `58` status `ready` deltaP `0.8666` edge `24.4787` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.8137` n `58` status `ready` deltaP `0.8666` edge `24.4787` maxDD `0.0`
- `market_context_high->unknown_4h` score `98.6982` n `253` status `ready` deltaP `4.0025` edge `8.2071` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.4844` n `58` status `ready` deltaP `7.1646` edge `7.9926` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.4844` n `58` status `ready` deltaP `7.1646` edge `7.9926` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.9159` n `74` status `ready` deltaP `-7.1006` edge `1.7346` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2546` n `58` status `ready` deltaP `35.5913` edge `0.0551` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2546` n `58` status `ready` deltaP `35.5913` edge `0.0551` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6946` n `74` status `ready` deltaP `25.1159` edge `0.2781` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9826` n `74` status `ready` deltaP `20.0272` edge `0.0063` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9058` n `74` status `ready` deltaP `16.966` edge `0.0056` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7276` n `74` status `ready` deltaP `12.6072` edge `0.0024` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.6566` n `74` status `ready` deltaP `21.2867` edge `-0.0461` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.3638` n `58` status `ready` deltaP `14.1558` edge `0.0057` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3638` n `58` status `ready` deltaP `14.1558` edge `0.0057` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0791` n `58` status `ready` deltaP `5.2447` edge `0.0023` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0791` n `58` status `ready` deltaP `5.2447` edge `0.0023` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
