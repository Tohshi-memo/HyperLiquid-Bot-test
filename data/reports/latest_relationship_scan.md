# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T20:22:37.780547+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12454`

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

- `risk_on_high->unknown_24h` score `839.1273` n `37` status `ready` deltaP `0.8666` edge `69.9215` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `839.1273` n `37` status `ready` deltaP `0.8666` edge `69.9215` maxDD `0.0`
- `market_context_high->unknown_24h` score `634.9077` n `157` status `ready` deltaP `0.8666` edge `52.9032` maxDD `0.0`
- `news_risk_high->unknown_24h` score `506.2317` n `74` status `ready` deltaP `0.8666` edge `42.1802` maxDD `0.0`
- `market_context_high->unknown_4h` score `110.0809` n `233` status `ready` deltaP `5.2555` edge `9.1473` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `75.6147` n `58` status `ready` deltaP `8.689` edge `6.2433` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `75.6147` n `58` status `ready` deltaP `8.689` edge `6.2433` maxDD `0.0`
- `risk_on_high->fx_24h` score `3.1019` n `37` status `ready` deltaP `34.5965` edge `0.049` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1019` n `37` status `ready` deltaP `34.5965` edge `0.049` maxDD `-0.3591`
- `news_risk_high->metal_4h` score `1.0098` n `74` status `ready` deltaP `18.4904` edge `0.0041` maxDD `-0.4576`
- `news_risk_high->commodity_24h` score `0.8945` n `74` status `ready` deltaP `17.6636` edge `0.2252` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.8123` n `74` status `ready` deltaP `22.1532` edge `-0.0389` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.567` n `74` status `ready` deltaP `10.8108` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5106` n `74` status `ready` deltaP `14.9967` edge `0.0005` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.2572` n `157` status `ready` deltaP `16.7449` edge `0.0261` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.0877` n `74` status `ready` deltaP `5.4216` edge `-0.0013` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0569` n `58` status `ready` deltaP `9.1253` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0569` n `58` status `ready` deltaP `9.1253` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
