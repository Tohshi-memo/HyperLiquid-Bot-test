# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T23:07:33.415643+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12279`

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

- `risk_on_high->unknown_24h` score `578.4428` n `48` status `ready` deltaP `0.8651` edge `48.1978` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `578.4428` n `48` status `ready` deltaP `0.8651` edge `48.1978` maxDD `0.0`
- `market_context_high->unknown_24h` score `566.4728` n `168` status `ready` deltaP `0.8651` edge `47.2003` maxDD `0.0`
- `news_risk_high->unknown_24h` score `495.9764` n `74` status `ready` deltaP `0.8651` edge `41.3256` maxDD `0.0`
- `market_context_high->unknown_4h` score `135.5918` n `233` status `ready` deltaP `5.2423` edge `11.2733` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `101.1257` n `58` status `ready` deltaP `8.6758` edge `8.3693` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `101.1257` n `58` status `ready` deltaP `8.6758` edge `8.3693` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.7601` n `74` status `ready` deltaP `-5.903` edge `0.8803` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.3262` n `48` status `ready` deltaP `36.9954` edge `0.0517` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.3262` n `48` status `ready` deltaP `36.9954` edge `0.0517` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.194` n `74` status `ready` deltaP `19.4332` edge `0.2518` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.972` n `74` status `ready` deltaP `18.1229` edge `0.0034` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.879` n `74` status `ready` deltaP `22.2669` edge `-0.0341` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.5647` n `168` status `ready` deltaP `18.543` edge `0.0282` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.5299` n `74` status `ready` deltaP `10.3617` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4657` n `74` status `ready` deltaP `14.4658` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0278` n `58` status `ready` deltaP `8.5944` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0278` n `58` status `ready` deltaP `8.5944` edge `-0.0003` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.2075` n `58` status `ready` deltaP `2.9992` edge `0.0008` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
