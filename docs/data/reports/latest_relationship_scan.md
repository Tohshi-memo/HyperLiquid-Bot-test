# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T10:52:33.336251+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12467`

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

- `news_risk_high->unknown_24h` score `428.8904` n `74` status `ready` deltaP `0.8651` edge `35.7351` maxDD `0.0`
- `market_context_high->unknown_24h` score `372.3056` n `214` status `ready` deltaP `0.8651` edge `31.0197` maxDD `0.0`
- `risk_on_high->unknown_24h` score `337.8956` n `58` status `ready` deltaP `0.8651` edge `28.1522` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `337.8956` n `58` status `ready` deltaP `0.8651` edge `28.1522` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.6482` n `233` status `ready` deltaP `5.7128` edge `10.8582` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.1821` n `58` status `ready` deltaP `9.1463` edge `7.9542` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.1821` n `58` status `ready` deltaP `9.1463` edge `7.9542` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.9974` n `74` status `ready` deltaP `-6.2024` edge `1.2354` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1971` n `58` status `ready` deltaP `35.6819` edge `0.0497` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1971` n `58` status `ready` deltaP `35.6819` edge `0.0497` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0093` n `74` status `ready` deltaP `26.0076` edge `0.3125` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8842` n `74` status `ready` deltaP `19.1125` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.2998` n `58` status `ready` deltaP `13.2411` edge `0.0036` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2998` n `58` status `ready` deltaP `13.2411` edge `0.0036` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1951` n `74` status `ready` deltaP `17.7686` edge `-0.0611` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.1934` n `74` status `ready` deltaP `11.6307` edge `-0.0182` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `-0.0213` n `74` status `ready` deltaP `4.0743` edge `-0.0063` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
