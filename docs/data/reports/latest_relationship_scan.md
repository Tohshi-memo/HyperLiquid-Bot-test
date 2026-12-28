# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T21:52:39.185036+00:00`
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

- `risk_on_high->unknown_24h` score `737.3828` n `43` status `ready` deltaP `0.8651` edge `61.4428` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `737.3828` n `43` status `ready` deltaP `0.8651` edge `61.4428` maxDD `0.0`
- `market_context_high->unknown_24h` score `608.5472` n `163` status `ready` deltaP `0.8651` edge `50.7065` maxDD `0.0`
- `news_risk_high->unknown_24h` score `496.6736` n `74` status `ready` deltaP `0.8651` edge `41.3837` maxDD `0.0`
- `market_context_high->unknown_4h` score `121.4258` n `233` status `ready` deltaP `5.2423` edge `10.0928` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `86.9597` n `58` status `ready` deltaP `8.6758` edge `7.1888` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `86.9597` n `58` status `ready` deltaP `8.6758` edge `7.1888` maxDD `0.0`
- `risk_on_high->fx_24h` score `3.233` n `43` status `ready` deltaP `36.0264` edge `0.0504` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.233` n `43` status `ready` deltaP `36.0264` edge `0.0504` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.0593` n `74` status `ready` deltaP `18.5682` edge `0.2403` maxDD `-3.596`
- `news_risk_high->metal_4h` score `1.0023` n `74` status `ready` deltaP `18.4273` edge `0.0039` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.855` n `74` status `ready` deltaP `22.2669` edge `-0.0361` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4912` n `74` status `ready` deltaP `14.7702` edge `0.0004` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.3165` n `163` status `ready` deltaP `17.7213` edge `0.0272` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.0963` n `74` status `ready` deltaP `5.5713` edge `-0.0012` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0444` n `58` status `ready` deltaP `8.8988` edge `-0.0002` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
