# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T00:07:40.638182+00:00`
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

- `market_context_high->unknown_24h` score `534.0056` n `172` status `ready` deltaP `0.8651` edge `44.4947` maxDD `0.0`
- `news_risk_high->unknown_24h` score `495.896` n `74` status `ready` deltaP `0.8651` edge `41.3189` maxDD `0.0`
- `risk_on_high->unknown_24h` score `470.318` n `52` status `ready` deltaP `0.8651` edge `39.1874` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `470.318` n `52` status `ready` deltaP `0.8651` edge `39.1874` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.785` n `233` status `ready` deltaP `5.2423` edge `11.0394` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.3189` n `58` status `ready` deltaP `8.6758` edge `8.1354` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.3189` n `58` status `ready` deltaP `8.6758` edge `8.1354` maxDD `0.0`
- `news_risk_high->unknown_1h` score `10.0181` n `74` status `ready` deltaP `-5.7533` edge `0.9008` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.3726` n `52` status `ready` deltaP `37.6364` edge `0.0513` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.3726` n `52` status `ready` deltaP `37.6364` edge `0.0513` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.2962` n `74` status `ready` deltaP `20.1253` edge `0.2603` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9404` n `74` status `ready` deltaP `17.8185` edge `0.0028` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8802` n `74` status `ready` deltaP `22.2669` edge `-0.034` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6206` n `172` status `ready` deltaP `19.1659` edge `0.0287` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.579` n `74` status `ready` deltaP `10.9605` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5046` n `74` status `ready` deltaP `14.9224` edge `0.0005` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1274` n `74` status `ready` deltaP `6.1701` edge `-0.0012` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0531` n `58` status `ready` deltaP `9.051` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0531` n `58` status `ready` deltaP `9.051` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
