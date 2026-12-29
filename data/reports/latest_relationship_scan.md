# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T05:52:32.240805+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12528`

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

- `market_context_high->unknown_24h` score `495.1975` n `195` status `ready` deltaP `0.8636` edge `41.2607` maxDD `0.0`
- `news_risk_high->unknown_24h` score `433.7959` n `74` status `ready` deltaP `0.8636` edge `36.1439` maxDD `0.0`
- `risk_on_high->unknown_24h` score `342.8011` n `58` status `ready` deltaP `0.8636` edge `28.561` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `342.8011` n `58` status `ready` deltaP `0.8636` edge `28.561` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.1468` n `233` status `ready` deltaP `6.7644` edge `11.0594` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.6806` n `58` status `ready` deltaP `10.1979` edge `8.1554` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.6806` n `58` status `ready` deltaP `10.1979` edge `8.1554` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8369` n `74` status `ready` deltaP `-5.903` edge `0.8867` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0704` n `58` status `ready` deltaP `34.5631` edge `0.0466` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0704` n `58` status `ready` deltaP `34.5631` edge `0.0466` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7726` n `74` status `ready` deltaP `23.9602` edge `0.2958` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.7636` n `74` status `ready` deltaP `17.8144` edge `0.0028` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6712` n `74` status `ready` deltaP `12.0084` edge `0.0017` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.5322` n `74` status `ready` deltaP `14.4699` edge `-0.0089` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.5272` n `74` status `ready` deltaP `19.444` edge `-0.0446` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.4736` n `195` status `ready` deltaP `17.9142` edge `0.0248` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2214` n `58` status `ready` deltaP `11.943` edge `0.0022` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2214` n `58` status `ready` deltaP `11.943` edge `0.0022` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0355` n `74` status `ready` deltaP `4.8228` edge `-0.004` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1156` n `58` status `ready` deltaP `4.6459` edge `0.0016` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
