# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T07:07:29.199506+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11995`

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

- `news_risk_high->unknown_24h` score `690.1152` n `74` status `ready` deltaP `2.4306` edge `57.4934` maxDD `0.0`
- `market_context_high->unknown_24h` score `506.7824` n `110` status `ready` deltaP `1.5215` edge `42.2261` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.6381` n `58` status `ready` deltaP `10.3659` edge `11.5674` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.6381` n `58` status `ready` deltaP `10.3659` edge `11.5674` maxDD `0.0`
- `market_context_high->unknown_4h` score `72.4787` n `190` status `ready` deltaP `5.6291` edge `6.0113` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.2723` n `74` status `ready` deltaP `-4.406` edge `0.163` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0096` n `74` status `ready` deltaP `18.338` edge `0.0051` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7312` n `74` status `ready` deltaP `22.0392` edge `-0.0449` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5179` n `74` status `ready` deltaP `10.212` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4996` n `74` status `ready` deltaP `14.8442` edge `0.0006` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1477` n `74` status `ready` deltaP `6.4695` edge `-0.0006` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1739` n `202` status `ready` deltaP `7.3798` edge `0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.2153` n `58` status `ready` deltaP `2.8495` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2153` n `58` status `ready` deltaP `2.8495` edge `0.0008` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2399` n `74` status `ready` deltaP `5.5511` edge `0.0308` maxDD `-3.8849`
- `market_context_high->index_24h` score `-0.3263` n `110` status `ready` deltaP `16.4236` edge `0.0137` maxDD `-2.535`
- `news_risk_high->index_1h` score `-0.3317` n `74` status `ready` deltaP `-2.2536` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.39` n `202` status `ready` deltaP `2.3715` edge `-0.0014` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
