# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T06:07:31.561231+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12918`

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

- `risk_on_high->unknown_24h` score `389.1718` n `54` status `ready` deltaP `0.8681` edge `32.4252` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.1718` n `54` status `ready` deltaP `0.8681` edge `32.4252` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.2642` n `74` status `ready` deltaP `0.8681` edge `31.9329` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.9498` n `219` status `ready` deltaP `0.8681` edge `31.6567` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.7368` n `54` status `ready` deltaP `7.4695` edge `7.2616` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.7368` n `54` status `ready` deltaP `7.4695` edge `7.2616` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.3715` n `254` status `ready` deltaP `3.1388` edge `4.2773` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `8.7308` n `80` status `ready` deltaP `-5.3293` edge `0.7907` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0461` n `54` status `ready` deltaP `42.1875` edge `0.0692` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0461` n `54` status `ready` deltaP `42.1875` edge `0.0692` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5824` n `74` status `ready` deltaP `25.0891` edge `0.2639` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.562` n `74` status `ready` deltaP `26.3795` edge `-0.0046` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.0564` n `54` status `ready` deltaP `17.4063` edge `0.0081` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0564` n `54` status `ready` deltaP `17.4063` edge `0.0081` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8718` n `74` status `ready` deltaP `18.8077` edge `0.0052` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7313` n `74` status `ready` deltaP `15.5941` edge `0.0002` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.3374` n `80` status `ready` deltaP `10.3967` edge `0.0008` maxDD `-0.1481`
- `news_risk_high->metal_1h` score `0.324` n `80` status `ready` deltaP `8.5105` edge `0.0084` maxDD `-0.221`
- `risk_on_high->unknown_1h` score `0.225` n `54` status `ready` deltaP `-3.8478` edge `0.0714` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.225` n `54` status `ready` deltaP `-3.8478` edge `0.0714` maxDD `-1.1601`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
