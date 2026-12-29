# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T17:52:32.311142+00:00`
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

- `news_risk_high->unknown_24h` score `387.6596` n `74` status `ready` deltaP `0.8651` edge `32.2992` maxDD `0.0`
- `market_context_high->unknown_24h` score `335.2508` n `227` status `ready` deltaP `0.8651` edge `27.9318` maxDD `0.0`
- `risk_on_high->unknown_24h` score `296.6648` n `58` status `ready` deltaP `0.8651` edge `24.7163` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `296.6648` n `58` status `ready` deltaP `0.8651` edge `24.7163` maxDD `0.0`
- `market_context_high->unknown_4h` score `127.3865` n `234` status `ready` deltaP `3.7458` edge `10.5995` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.6532` n `58` status `ready` deltaP `7.1646` edge `8.09` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.6532` n `58` status `ready` deltaP `7.1646` edge `8.09` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.7699` n `74` status `ready` deltaP `-7.1006` edge `1.6391` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2187` n `58` status `ready` deltaP `35.6819` edge `0.0515` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2187` n `58` status `ready` deltaP `35.6819` edge `0.0515` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.806` n `74` status `ready` deltaP `25.1426` edge `0.2922` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8878` n `74` status `ready` deltaP `19.1125` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.7144` n `74` status `ready` deltaP `12.4575` edge `0.0023` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.5529` n `74` status `ready` deltaP `14.0697` edge `-0.0045` maxDD `-0.4576`
- `risk_on_high->fx_4h` score `0.3022` n `58` status `ready` deltaP `13.2411` edge `0.0039` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3022` n `58` status `ready` deltaP `13.2411` edge `0.0039` maxDD `-0.2748`
- `news_risk_high->metal_24h` score `0.1928` n `74` status `ready` deltaP `18.1146` edge `-0.0636` maxDD `-0.2877`
- `news_risk_high->metal_1h` score `0.0877` n `74` status `ready` deltaP `5.5713` edge `-0.0023` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0876` n `58` status `ready` deltaP `5.095` edge `0.0022` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0876` n `58` status `ready` deltaP `5.095` edge `0.0022` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
