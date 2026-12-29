# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T08:52:28.623162+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12487`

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

- `news_risk_high->unknown_24h` score `430.4959` n `74` status `ready` deltaP `0.8636` edge `35.8689` maxDD `0.0`
- `market_context_high->unknown_24h` score `418.4239` n `207` status `ready` deltaP `0.8636` edge `34.8629` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.5011` n `58` status `ready` deltaP `0.8636` edge `28.286` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.5011` n `58` status `ready` deltaP `0.8636` edge `28.286` maxDD `0.0`
- `market_context_high->unknown_4h` score `131.0368` n `233` status `ready` deltaP `6.475` edge `10.8855` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `96.5707` n `58` status `ready` deltaP `9.9085` edge `7.9815` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `96.5707` n `58` status `ready` deltaP `9.9085` edge `7.9815` maxDD `0.0`
- `news_risk_high->unknown_1h` score `14.4006` n `74` status `ready` deltaP `-6.3521` edge `1.27` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1773` n `58` status `ready` deltaP `35.5994` edge `0.0486` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1773` n `58` status `ready` deltaP `35.5994` edge `0.0486` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.995` n `74` status `ready` deltaP `26.0327` edge `0.3105` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.9098` n `74` status `ready` deltaP `19.4174` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.3268` n `74` status `ready` deltaP `12.6977` edge `-0.0142` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3165` n `58` status `ready` deltaP `13.546` edge `0.0037` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.2558` n `74` status `ready` deltaP `17.7169` edge `-0.0557` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.1` n `207` status `ready` deltaP `14.8182` edge `0.0194` maxDD `-1.4548`
- `news_risk_high->metal_1h` score `-0.0268` n `74` status `ready` deltaP `3.9246` edge `-0.006` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1149` n `58` status `ready` deltaP `4.6459` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
