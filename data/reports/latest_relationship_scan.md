# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T09:37:27.904146+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11704`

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

- `news_risk_high->unknown_24h` score `638.8232` n `74` status `ready` deltaP `2.0797` edge `53.2214` maxDD `0.0`
- `market_context_high->unknown_24h` score `605.3164` n `120` status `ready` deltaP `1.2464` edge `50.4391` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `142.4469` n `58` status `ready` deltaP `10.0457` edge `11.8036` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `142.4469` n `58` status `ready` deltaP `10.0457` edge `11.8036` maxDD `0.0`
- `market_context_high->unknown_4h` score `57.6185` n `200` status `ready` deltaP `5.5457` edge `4.7735` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.0373` n `74` status `ready` deltaP `18.5795` edge `0.0058` maxDD `-0.4576`
- `news_risk_high->unknown_1h` score `1.0364` n `74` status `ready` deltaP `-5.0297` edge `0.1475` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `0.7355` n `74` status `ready` deltaP `22.1532` edge `-0.0453` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.4864` n `74` status `ready` deltaP `14.7702` edge `0.0` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4474` n `74` status `ready` deltaP `9.3908` edge `0.0005` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1387` n `74` status `ready` deltaP `6.2518` edge `-0.0003` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0413` n `58` status `ready` deltaP `8.8988` edge `-0.0006` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1844` n `212` status `ready` deltaP `7.4492` edge `0.0` maxDD `-0.8642`
- `news_risk_high->crypto_alt_1h` score `-0.261` n `74` status `ready` deltaP `5.1752` edge `0.0306` maxDD `-3.8849`
- `risk_on_high->fx_1h` score `-0.2611` n `58` status `ready` deltaP `2.0283` edge `0.0004` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2611` n `58` status `ready` deltaP `2.0283` edge `0.0004` maxDD `-0.1253`
- `market_context_high->fx_1h` score `-0.3111` n `212` status `ready` deltaP `3.7687` edge `-0.0006` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.3349` n `74` status `ready` deltaP `-2.329` edge `-0.0002` maxDD `-0.1763`
- `news_risk_high->commodity_24h` score `-0.3706` n `74` status `ready` deltaP `10.2112` edge `0.1127` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
