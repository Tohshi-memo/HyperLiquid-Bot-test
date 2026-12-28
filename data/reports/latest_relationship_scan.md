# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T18:22:36.249689+00:00`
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

- `news_risk_high->unknown_24h` score `551.242` n `74` status `ready` deltaP `1.0399` edge `45.9299` maxDD `0.0`
- `market_context_high->unknown_24h` score `532.1731` n `155` status `ready` deltaP `0.3947` edge `44.3495` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `92.7944` n `234` status `ready` deltaP `4.9953` edge `7.7085` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `89.1053` n `58` status `ready` deltaP `8.8415` edge `7.3665` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `89.1053` n `58` status `ready` deltaP `8.8415` edge `7.3665` maxDD `0.0`
- `news_risk_high->metal_4h` score `0.9708` n `74` status `ready` deltaP `18.0331` edge `0.0039` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7775` n `74` status `ready` deltaP `22.1532` edge `-0.0418` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `0.643` n `74` status `ready` deltaP `16.2771` edge `0.2022` maxDD `-3.596`
- `news_risk_high->fx_1h` score `0.5551` n `74` status `ready` deltaP `10.6611` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5215` n `74` status `ready` deltaP `15.1491` edge `0.0004` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.3649` n `155` status `ready` deltaP `16.375` edge `0.026` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1236` n `74` status `ready` deltaP `6.0204` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0641` n `58` status `ready` deltaP `9.2777` edge `-0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0641` n `58` status `ready` deltaP `9.2777` edge `-0.0002` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1912` n `58` status `ready` deltaP `3.2986` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1912` n `58` status `ready` deltaP `3.2986` edge `0.0009` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2175` n `239` status `ready` deltaP `6.8424` edge `-0.0002` maxDD `-0.8642`
- `news_risk_high->index_1h` score `-0.4088` n `74` status `ready` deltaP `-3.6009` edge `-0.0012` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.4201` n `239` status `ready` deltaP `1.7331` edge `-0.001` maxDD `-0.486`
- `news_risk_high->crypto_alt_1h` score `-0.4292` n `74` status `ready` deltaP `3.1559` edge `0.0225` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
