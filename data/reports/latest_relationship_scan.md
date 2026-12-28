# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T06:07:35.588419+00:00`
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

- `news_risk_high->unknown_24h` score `703.3428` n `74` status `ready` deltaP `2.4306` edge `58.5957` maxDD `0.0`
- `market_context_high->unknown_24h` score `494.2781` n `106` status `ready` deltaP `1.4872` edge `41.1843` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.8955` n `58` status `ready` deltaP `10.8232` edge `11.5858` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.8955` n `58` status `ready` deltaP `10.8232` edge `11.5858` maxDD `0.0`
- `market_context_high->unknown_4h` score `81.5036` n `186` status `ready` deltaP `5.9845` edge `6.761` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `2.7326` n `74` status `ready` deltaP `-4.1066` edge `0.2827` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0752` n `74` status `ready` deltaP `18.9477` edge `0.0065` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7504` n `74` status `ready` deltaP `22.0392` edge `-0.0433` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5275` n `74` status `ready` deltaP `15.1491` edge `0.0009` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1679` n `74` status `ready` deltaP `6.7689` edge `0.0` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.068` n `58` status `ready` deltaP `9.2777` edge `0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.068` n `58` status `ready` deltaP `9.2777` edge `0.0003` maxDD `-0.2748`
- `market_context_high->index_24h` score `0.0073` n `106` status `ready` deltaP `18.6878` edge `0.0188` maxDD `-2.0622`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.1936` n `198` status `ready` deltaP `7.0148` edge `0.0` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2399` n `74` status `ready` deltaP `5.5511` edge `0.0308` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3317` n `74` status `ready` deltaP `-2.2536` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.4176` n `198` status `ready` deltaP `1.8705` edge `-0.0016` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
