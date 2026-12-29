# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T00:37:30.716223+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12267`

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

- `market_context_high->unknown_24h` score `534.302` n `174` status `ready` deltaP `0.8651` edge `44.5194` maxDD `0.0`
- `risk_on_high->unknown_24h` score `489.1856` n `54` status `ready` deltaP `0.8651` edge `40.7597` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `489.1856` n `54` status `ready` deltaP `0.8651` edge `40.7597` maxDD `0.0`
- `news_risk_high->unknown_24h` score `488.8976` n `74` status `ready` deltaP `0.8651` edge `40.7357` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.8464` n `233` status `ready` deltaP `5.3945` edge `11.0435` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.3802` n `58` status `ready` deltaP `8.828` edge `8.1395` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.3802` n `58` status `ready` deltaP `8.828` edge `8.1395` maxDD `0.0`
- `news_risk_high->unknown_1h` score `10.0193` n `74` status `ready` deltaP `-5.7533` edge `0.9009` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.3798` n `54` status `ready` deltaP `37.9213` edge `0.05` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.3798` n `54` status `ready` deltaP `37.9213` edge `0.05` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.3447` n `74` status `ready` deltaP `20.4713` edge `0.2642` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9101` n `74` status `ready` deltaP `17.5141` edge `0.0023` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.879` n `74` status `ready` deltaP `22.2669` edge `-0.0341` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6446` n `174` status `ready` deltaP `19.4666` edge `0.0287` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.6042` n `74` status `ready` deltaP `11.2599` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5302` n `74` status `ready` deltaP `15.2269` edge `0.0006` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1111` n `74` status `ready` deltaP `5.8707` edge `-0.0013` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0697` n `58` status `ready` deltaP `9.3555` edge `0.0` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0697` n `58` status `ready` deltaP `9.3555` edge `0.0` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1593` n `58` status `ready` deltaP `3.8974` edge `0.001` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
