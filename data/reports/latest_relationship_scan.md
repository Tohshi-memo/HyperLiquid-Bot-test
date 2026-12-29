# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T23:22:34.053333+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12788`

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

- `news_risk_high->unknown_24h` score `384.9105` n `74` status `ready` deltaP `0.8666` edge `32.0701` maxDD `0.0`
- `market_context_high->unknown_24h` score `332.5017` n `227` status `ready` deltaP `0.8666` edge `27.7027` maxDD `0.0`
- `risk_on_high->unknown_24h` score `293.9157` n `58` status `ready` deltaP `0.8666` edge `24.4872` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `293.9157` n `58` status `ready` deltaP `0.8666` edge `24.4872` maxDD `0.0`
- `risk_on_high->unknown_4h` score `103.8236` n `58` status `ready` deltaP `7.1646` edge `8.6042` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `103.8236` n `58` status `ready` deltaP `7.1646` edge `8.6042` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.1712` n `256` status `ready` deltaP `4.0396` edge `8.3296` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `19.9939` n `74` status `ready` deltaP `-6.9509` edge `1.7401` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.2618` n `58` status `ready` deltaP `35.5913` edge `0.0557` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.2618` n `58` status `ready` deltaP `35.5913` edge `0.0557` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.6689` n `74` status `ready` deltaP `25.1159` edge `0.2748` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.996` n `74` status `ready` deltaP `20.1796` edge `0.0064` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8924` n `74` status `ready` deltaP `16.8136` edge `0.0055` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7354` n `74` status `ready` deltaP `21.8066` edge `-0.043` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.7168` n `74` status `ready` deltaP `12.4575` edge `0.0025` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.3725` n `58` status `ready` deltaP `14.3082` edge `0.0058` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3725` n `58` status `ready` deltaP `14.3082` edge `0.0058` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1391` n `74` status `ready` deltaP `6.3198` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0861` n `58` status `ready` deltaP `5.095` edge `0.0024` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0861` n `58` status `ready` deltaP `5.095` edge `0.0024` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
