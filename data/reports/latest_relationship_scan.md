# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T04:37:28.854930+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12638`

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

- `market_context_high->unknown_24h` score `488.0047` n `190` status `ready` deltaP `0.8636` edge `40.6613` maxDD `0.0`
- `news_risk_high->unknown_24h` score `455.8759` n `74` status `ready` deltaP `0.8636` edge `37.9839` maxDD `0.0`
- `risk_on_high->unknown_24h` score `364.8811` n `58` status `ready` deltaP `0.8636` edge `30.401` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `364.8811` n `58` status `ready` deltaP `0.8636` edge `30.401` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.2704` n `233` status `ready` deltaP `6.7644` edge `11.0697` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.8042` n `58` status `ready` deltaP `10.1979` edge `8.1657` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.8042` n `58` status `ready` deltaP `10.1979` edge `8.1657` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.6557` n `74` status `ready` deltaP `-6.0527` edge `0.8726` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.038` n `58` status `ready` deltaP `34.2177` edge `0.0462` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.038` n `58` status `ready` deltaP `34.2177` edge `0.0462` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6692` n `74` status `ready` deltaP `23.0966` edge `0.2883` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.7186` n `74` status `ready` deltaP `17.3578` edge `0.0021` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6688` n `74` status `ready` deltaP `12.0084` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->metal_24h` score `0.6335` n `74` status `ready` deltaP `20.3076` edge `-0.0415` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6189` n `190` status `ready` deltaP `19.4446` edge `0.0267` maxDD `-1.0474`
- `news_risk_high->metal_4h` score `0.6158` n `74` status `ready` deltaP `15.231` edge `-0.007` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.1922` n `58` status `ready` deltaP `11.4864` edge `0.0015` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1922` n `58` status `ready` deltaP `11.4864` edge `0.0015` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0301` n `74` status `ready` deltaP `4.6731` edge `-0.0037` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1172` n `58` status `ready` deltaP `4.6459` edge `0.0014` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
