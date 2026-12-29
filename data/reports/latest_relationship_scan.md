# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T11:23:25.345234+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12470`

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

- `news_risk_high->unknown_24h` score `428.0228` n `74` status `ready` deltaP `0.8651` edge `35.6628` maxDD `0.0`
- `market_context_high->unknown_24h` score `361.556` n `216` status `ready` deltaP `0.8651` edge `30.1239` maxDD `0.0`
- `risk_on_high->unknown_24h` score `337.028` n `58` status `ready` deltaP `0.8651` edge `28.0799` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `337.028` n `58` status `ready` deltaP `0.8651` edge `28.0799` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.2351` n `233` status `ready` deltaP `5.408` edge `10.8258` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `95.7689` n `58` status `ready` deltaP `8.8415` edge `7.9218` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.7689` n `58` status `ready` deltaP `8.8415` edge `7.9218` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.8474` n `74` status `ready` deltaP `-6.5018` edge `1.2249` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1995` n `58` status `ready` deltaP `35.6819` edge `0.0499` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1995` n `58` status `ready` deltaP `35.6819` edge `0.0499` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0101` n `74` status `ready` deltaP `26.0076` edge `0.3126` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8696` n `74` status `ready` deltaP `18.9601` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6473` n `74` status `ready` deltaP `11.709` edge `0.0017` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2903` n `58` status `ready` deltaP `13.0887` edge `0.0034` maxDD `-0.2748`
- `news_risk_high->metal_4h` score `0.1934` n `74` status `ready` deltaP `11.6307` edge `-0.0182` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.1891` n `74` status `ready` deltaP `17.7686` edge `-0.0616` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0159` n `74` status `ready` deltaP `4.0743` edge `-0.0056` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1312` n `58` status `ready` deltaP `4.3465` edge `0.0016` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1312` n `58` status `ready` deltaP `4.3465` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
