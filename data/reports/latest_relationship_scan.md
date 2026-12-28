# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T18:52:33.996762+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12426`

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

- `risk_on_high->unknown_24h` score `630.3664` n `31` status `ready` deltaP `1.0399` edge `52.5236` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `630.3664` n `31` status `ready` deltaP `1.0399` edge `52.5236` maxDD `0.0`
- `market_context_high->unknown_24h` score `570.1771` n `155` status `ready` deltaP `0.3947` edge `47.5165` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `537.2836` n `74` status `ready` deltaP `1.0399` edge `44.7667` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.956` n `234` status `ready` deltaP `5.2702` edge `8.3868` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `84.5799` n `58` status `ready` deltaP `8.689` edge `6.9904` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `84.5799` n `58` status `ready` deltaP `8.689` edge `6.9904` maxDD `0.0`
- `risk_on_high->fx_24h` score `2.9249` n `31` status `ready` deltaP `32.5041` edge `0.0482` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `2.9249` n `31` status `ready` deltaP `32.5041` edge `0.0482` maxDD `-0.3591`
- `news_risk_high->metal_4h` score `0.9842` n `74` status `ready` deltaP `18.1855` edge `0.004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7847` n `74` status `ready` deltaP `22.1532` edge `-0.0412` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `0.707` n `74` status `ready` deltaP `16.6237` edge `0.2081` maxDD `-3.596`
- `news_risk_high->fx_1h` score `0.567` n `74` status `ready` deltaP `10.8108` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5471` n `74` status `ready` deltaP `15.454` edge `0.0005` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.3637` n `155` status `ready` deltaP `16.375` edge `0.0259` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1236` n `74` status `ready` deltaP `6.0204` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0807` n `58` status `ready` deltaP `9.5826` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0807` n `58` status `ready` deltaP `9.5826` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1834` n `58` status `ready` deltaP `3.4483` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
