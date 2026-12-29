# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T00:52:40.050012+00:00`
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

- `market_context_high->unknown_24h` score `526.3844` n `175` status `ready` deltaP `0.8651` edge `43.8596` maxDD `0.0`
- `news_risk_high->unknown_24h` score `488.8652` n `74` status `ready` deltaP `0.8651` edge `40.733` maxDD `0.0`
- `risk_on_high->unknown_24h` score `464.8808` n `55` status `ready` deltaP `0.8651` edge `38.7343` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `464.8808` n `55` status `ready` deltaP `0.8651` edge `38.7343` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.2463` n `233` status `ready` deltaP `5.408` edge `10.9934` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.7801` n `58` status `ready` deltaP `8.8415` edge `8.0894` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.7801` n `58` status `ready` deltaP `8.8415` edge `8.0894` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9977` n `74` status `ready` deltaP `-5.903` edge `0.9001` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.3798` n `55` status `ready` deltaP `38.056` edge `0.0491` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.3798` n `55` status `ready` deltaP `38.056` edge `0.0491` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.3685` n `74` status `ready` deltaP `20.6443` edge `0.2661` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.9004` n `74` status `ready` deltaP `17.4233` edge `0.0021` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8766` n `74` status `ready` deltaP `22.2669` edge `-0.0343` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.6552` n `175` status `ready` deltaP `19.6144` edge `0.0286` maxDD `-1.0474`
- `news_risk_high->fx_1h` score `0.6173` n `74` status `ready` deltaP `11.4096` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5373` n `74` status `ready` deltaP `15.3016` edge `0.0007` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.721` edge `-0.0015` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0744` n `58` status `ready` deltaP `9.4302` edge `0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0744` n `58` status `ready` deltaP `9.4302` edge `0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1507` n `58` status `ready` deltaP `4.0471` edge `0.0011` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
