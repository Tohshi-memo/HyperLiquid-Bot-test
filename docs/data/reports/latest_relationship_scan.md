# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T21:37:28.240265+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11912`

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

- `risk_on_high->unknown_24h` score `773.678` n `42` status `ready` deltaP `0.8651` edge `64.4674` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `773.678` n `42` status `ready` deltaP `0.8651` edge `64.4674` maxDD `0.0`
- `market_context_high->unknown_24h` score `617.2976` n `162` status `ready` deltaP `0.8651` edge `51.4357` maxDD `0.0`
- `news_risk_high->unknown_24h` score `496.8572` n `74` status `ready` deltaP `0.8651` edge `41.399` maxDD `0.0`
- `market_context_high->unknown_4h` score `116.0834` n `233` status `ready` deltaP `5.2423` edge `9.6476` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `81.6173` n `58` status `ready` deltaP `8.6758` edge `6.7436` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `81.6173` n `58` status `ready` deltaP `8.6758` edge `6.7436` maxDD `0.0`
- `risk_on_high->fx_24h` score `3.2129` n `42` status `ready` deltaP `35.8049` edge `0.0502` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2129` n `42` status `ready` deltaP `35.8049` edge `0.0502` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.0292` n `74` status `ready` deltaP `18.3952` edge `0.2376` maxDD `-3.596`
- `news_risk_high->metal_4h` score `1.0035` n `74` status `ready` deltaP `18.4273` edge `0.004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8502` n `74` status `ready` deltaP `22.2669` edge `-0.0365` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.524` n `74` status `ready` deltaP `10.2876` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4912` n `74` status `ready` deltaP `14.7702` edge `0.0004` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.3061` n `162` status `ready` deltaP `17.5509` edge `0.027` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.092` n `74` status `ready` deltaP `5.5044` edge `-0.0013` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.2114` n `58` status `ready` deltaP `2.9251` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2114` n `58` status `ready` deltaP `2.9251` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
