# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T19:07:28.886331+00:00`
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

- `risk_on_high->unknown_24h` score `645.4312` n `32` status `ready` deltaP `1.0399` edge `53.779` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `645.4312` n `32` status `ready` deltaP `1.0399` edge `53.779` maxDD `0.0`
- `market_context_high->unknown_24h` score `580.0903` n `155` status `ready` deltaP `0.3947` edge `48.3426` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `533.6428` n `74` status `ready` deltaP `1.0399` edge `44.4633` maxDD `0.0`
- `market_context_high->unknown_4h` score `106.1208` n `234` status `ready` deltaP `5.2702` edge `8.8172` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `81.7167` n `58` status `ready` deltaP `8.689` edge `6.7518` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `81.7167` n `58` status `ready` deltaP `8.689` edge `6.7518` maxDD `0.0`
- `risk_on_high->fx_24h` score `2.9571` n `32` status `ready` deltaP `32.9073` edge `0.0482` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `2.9571` n `32` status `ready` deltaP `32.9073` edge `0.0482` maxDD `-0.3591`
- `news_risk_high->metal_4h` score `0.9842` n `74` status `ready` deltaP `18.1855` edge `0.004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7871` n `74` status `ready` deltaP `22.1532` edge `-0.041` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `0.7386` n `74` status `ready` deltaP `16.797` edge `0.211` maxDD `-3.596`
- `news_risk_high->fx_1h` score `0.579` n `74` status `ready` deltaP `10.9605` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5471` n `74` status `ready` deltaP `15.454` edge `0.0005` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.2356` n `155` status `ready` deltaP `16.375` edge `0.0258` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1228` n `74` status `ready` deltaP `6.0204` edge `-0.0008` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0807` n `58` status `ready` deltaP `9.5826` edge `-0.0001` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0807` n `58` status `ready` deltaP `9.5826` edge `-0.0001` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1756` n `58` status `ready` deltaP `3.598` edge `0.0009` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
