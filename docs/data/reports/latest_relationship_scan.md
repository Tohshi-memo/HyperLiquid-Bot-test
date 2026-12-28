# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T17:37:38.350968+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12424`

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

- `news_risk_high->unknown_24h` score `555.5236` n `74` status `ready` deltaP `1.0399` edge `46.2867` maxDD `0.0`
- `market_context_high->unknown_24h` score `547.4337` n `152` status `ready` deltaP `0.382` edge `45.6213` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `92.8421` n `58` status `ready` deltaP `8.8415` edge `7.6779` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `92.8421` n `58` status `ready` deltaP `8.8415` edge `7.6779` maxDD `0.0`
- `market_context_high->unknown_4h` score `91.9181` n `231` status `ready` deltaP `4.9454` edge `7.6358` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9538` n `74` status `ready` deltaP `17.8807` edge `0.0035` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7631` n `74` status `ready` deltaP `22.1532` edge `-0.043` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.591` n `74` status `ready` deltaP `11.1102` edge `0.001` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.5442` n `74` status `ready` deltaP `15.7571` edge `0.193` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.507` n `74` status `ready` deltaP `14.9967` edge `0.0002` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.313` n `152` status `ready` deltaP `15.802` edge `0.0255` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1228` n `74` status `ready` deltaP `6.0204` edge `-0.0008` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1678` n `58` status `ready` deltaP `3.7477` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1678` n `58` status `ready` deltaP `3.7477` edge `0.0009` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2424` n `239` status `ready` deltaP `6.3933` edge `-0.0004` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3967` n `239` status `ready` deltaP `2.1822` edge `-0.001` maxDD `-0.486`
- `news_risk_high->crypto_alt_1h` score `-0.4292` n `74` status `ready` deltaP `3.1559` edge `0.0225` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.4337` n `74` status `ready` deltaP `-4.05` edge `-0.0014` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
