# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T13:52:29.266029+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12475`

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

- `news_risk_high->unknown_24h` score `412.2728` n `74` status `ready` deltaP `0.8651` edge `34.3503` maxDD `0.0`
- `market_context_high->unknown_24h` score `328.1912` n `226` status `ready` deltaP `0.8651` edge `27.3435` maxDD `0.0`
- `risk_on_high->unknown_24h` score `321.278` n `58` status `ready` deltaP `0.8651` edge `26.7674` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `321.278` n `58` status `ready` deltaP `0.8651` edge `26.7674` maxDD `0.0`
- `market_context_high->unknown_4h` score `129.3531` n `233` status `ready` deltaP `4.4933` edge `10.7584` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `94.8869` n `58` status `ready` deltaP `7.9268` edge `7.8544` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `94.8869` n `58` status `ready` deltaP `7.9268` edge `7.8544` maxDD `0.0`
- `news_risk_high->unknown_1h` score `13.7119` n `74` status `ready` deltaP `-6.9509` edge `1.2166` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2079` n `58` status `ready` deltaP `35.6819` edge `0.0506` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2079` n `58` status `ready` deltaP `35.6819` edge `0.0506` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `2.0218` n `74` status `ready` deltaP `26.0076` edge `0.3141` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8526` n `74` status `ready` deltaP `18.8077` edge `0.0036` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6844` n `74` status `ready` deltaP `12.1581` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3522` n `74` status `ready` deltaP `12.8502` edge `-0.0131` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.2793` n `58` status `ready` deltaP `12.9363` edge `0.003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2793` n `58` status `ready` deltaP `12.9363` edge `0.003` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1627` n `74` status `ready` deltaP `17.7686` edge `-0.0638` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `-0.0065` n `74` status `ready` deltaP `4.224` edge `-0.0054` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1071` n `58` status `ready` deltaP `4.7956` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1071` n `58` status `ready` deltaP `4.7956` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
