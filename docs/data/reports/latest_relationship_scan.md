# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T09:52:35.274738+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12462`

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

- `news_risk_high->unknown_24h` score `428.8484` n `74` status `ready` deltaP `0.8651` edge `35.7316` maxDD `0.0`
- `market_context_high->unknown_24h` score `397.556` n `210` status `ready` deltaP `0.8651` edge `33.1239` maxDD `0.0`
- `risk_on_high->unknown_24h` score `337.8536` n `58` status `ready` deltaP `0.8651` edge `28.1487` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `337.8536` n `58` status `ready` deltaP `0.8651` edge `28.1487` maxDD `0.0`
- `market_context_high->unknown_4h` score `130.8562` n `233` status `ready` deltaP `6.0177` edge `10.8735` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.3901` n `58` status `ready` deltaP `9.4512` edge `7.9695` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.3901` n `58` status `ready` deltaP `9.4512` edge `7.9695` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.9998` n `74` status `ready` deltaP `-6.3521` edge `1.2366` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1887` n `58` status `ready` deltaP `35.6819` edge `0.049` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1887` n `58` status `ready` deltaP `35.6819` edge `0.049` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0069` n `74` status `ready` deltaP `26.0076` edge `0.3122` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9098` n `74` status `ready` deltaP `19.4174` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `news_risk_high->metal_4h` score `0.265` n `74` status `ready` deltaP `12.2404` edge `-0.0163` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.2287` n `74` status `ready` deltaP `17.7686` edge `-0.0583` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0198` n `74` status `ready` deltaP `4.0743` edge `-0.0061` maxDD `-0.221`
- `market_context_high->fx_24h` score `-0.0438` n `210` status `ready` deltaP `13.9414` edge `0.0177` maxDD `-1.8104`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
