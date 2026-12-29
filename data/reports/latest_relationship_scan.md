# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T19:08:02.062864+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12611`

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

- `news_risk_high->unknown_24h` score `384.4412` n `74` status `ready` deltaP `0.8651` edge `32.031` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.0324` n `227` status `ready` deltaP `0.8651` edge `27.6636` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.4464` n `58` status `ready` deltaP `0.8651` edge `24.4481` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.4464` n `58` status `ready` deltaP `0.8651` edge `24.4481` maxDD `0.0`
- `market_context_high->unknown_4h` score `119.9798` n `239` status `ready` deltaP `3.8173` edge `9.9818` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.1084` n `58` status `ready` deltaP `7.1646` edge `8.0446` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.1084` n `58` status `ready` deltaP `7.1646` edge `8.0446` maxDD `0.0`
- `news_risk_high->unknown_1h` score `17.4199` n `74` status `ready` deltaP `-7.2503` edge `1.5276` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2295` n `58` status `ready` deltaP `35.6819` edge `0.0524` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2295` n `58` status `ready` deltaP `35.6819` edge `0.0524` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7716` n `74` status `ready` deltaP `25.1426` edge `0.2878` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9608` n `74` status `ready` deltaP `19.8747` edge `0.0055` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7647` n `74` status `ready` deltaP `13.0563` edge `0.0025` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.6595` n `74` status `ready` deltaP `14.8319` edge `-0.0007` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3496` n `58` status `ready` deltaP `14.0033` edge `0.0049` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3496` n `58` status `ready` deltaP `14.0033` edge `0.0049` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.3076` n `74` status `ready` deltaP `18.9797` edge `-0.0598` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.1064` n `74` status `ready` deltaP `5.8707` edge `-0.0019` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0549` n `58` status `ready` deltaP `5.6938` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
