# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T18:22:37.384896+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12547`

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

- `news_risk_high->unknown_24h` score `384.2792` n `74` status `ready` deltaP `0.8651` edge `32.0175` maxDD `0.0`
- `market_context_high->unknown_24h` score `331.8704` n `227` status `ready` deltaP `0.8651` edge `27.6501` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.2844` n `58` status `ready` deltaP `0.8651` edge `24.4346` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.2844` n `58` status `ready` deltaP `0.8651` edge `24.4346` maxDD `0.0`
- `market_context_high->unknown_4h` score `124.39` n `236` status `ready` deltaP `3.7748` edge `10.3496` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.5668` n `58` status `ready` deltaP `7.1646` edge `8.0828` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.5668` n `58` status `ready` deltaP `7.1646` edge `8.0828` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.0403` n `74` status `ready` deltaP `-7.2503` edge `1.5793` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2235` n `58` status `ready` deltaP `35.6819` edge `0.0519` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2235` n `58` status `ready` deltaP `35.6819` edge `0.0519` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.7919` n `74` status `ready` deltaP `25.1426` edge `0.2904` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.917` n `74` status `ready` deltaP `19.4174` edge `0.0049` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7395` n `74` status `ready` deltaP `12.7569` edge `0.0024` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.5941` n `74` status `ready` deltaP `14.3746` edge `-0.0031` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3211` n `58` status `ready` deltaP `13.546` edge `0.0043` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3211` n `58` status `ready` deltaP `13.546` edge `0.0043` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.2313` n `74` status `ready` deltaP `18.4606` edge `-0.0627` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.0877` n `74` status `ready` deltaP `5.5713` edge `-0.0023` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0713` n `58` status `ready` deltaP `5.3944` edge `0.0023` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0713` n `58` status `ready` deltaP `5.3944` edge `0.0023` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
