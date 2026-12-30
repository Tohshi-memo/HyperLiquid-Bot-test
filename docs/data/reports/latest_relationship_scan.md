# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T03:37:33.086697+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12723`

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

- `risk_on_high->unknown_24h` score `389.2246` n `54` status `ready` deltaP `0.8681` edge `32.4296` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.2246` n `54` status `ready` deltaP `0.8681` edge `32.4296` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.317` n `74` status `ready` deltaP `0.8681` edge `31.9373` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.0026` n `219` status `ready` deltaP `0.8681` edge `31.6611` maxDD `0.0`
- `risk_on_high->unknown_4h` score `139.4102` n `54` status `ready` deltaP `7.622` edge `11.5667` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.4102` n `54` status `ready` deltaP `7.622` edge `11.5667` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.0449` n `254` status `ready` deltaP `3.2913` edge `8.5824` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `10.9723` n `74` status `ready` deltaP `-6.9509` edge `0.9883` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0142` n `54` status `ready` deltaP `42.0138` edge `0.0677` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0142` n `54` status `ready` deltaP `42.0138` edge `0.0677` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5957` n `74` status `ready` deltaP `25.0891` edge `0.2656` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.1987` n `74` status `ready` deltaP `24.6434` edge `-0.0233` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.9907` n `54` status `ready` deltaP `16.6441` edge `0.0077` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9907` n `54` status `ready` deltaP `16.6441` edge `0.0077` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8061` n `74` status `ready` deltaP `18.0455` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7347` n `74` status `ready` deltaP `15.4416` edge `0.0015` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.712` n `74` status `ready` deltaP `12.4575` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1306` n `74` status `ready` deltaP `6.1701` edge `-0.0008` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0782` n `54` status `ready` deltaP `5.3504` edge `0.0017` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0782` n `54` status `ready` deltaP `5.3504` edge `0.0017` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
