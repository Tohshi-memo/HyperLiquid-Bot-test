# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T05:07:28.868414+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12040`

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

- `news_risk_high->unknown_24h` score `737.6376` n `74` status `ready` deltaP `2.4306` edge `61.4536` maxDD `0.0`
- `market_context_high->unknown_24h` score `381.8915` n `102` status `ready` deltaP `1.4502` edge `31.819` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `157.3656` n `56` status `ready` deltaP `11.2805` edge `13.0386` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `157.3656` n `56` status `ready` deltaP `11.2805` edge `13.0386` maxDD `0.0`
- `market_context_high->unknown_4h` score `90.8065` n `182` status `ready` deltaP `6.3354` edge `7.5339` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.0542` n `74` status `ready` deltaP `-3.9569` edge `0.3085` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.1116` n `74` status `ready` deltaP `19.2526` edge `0.0075` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7744` n `74` status `ready` deltaP `22.0392` edge `-0.0413` maxDD `-0.2877`
- `market_context_high->equity_24h` score `0.6708` n `102` status `ready` deltaP `14.7467` edge `0.3003` maxDD `-17.009`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5008` n `74` status `ready` deltaP `14.8442` edge `0.0007` maxDD `-0.3012`
- `market_context_high->index_24h` score `0.3499` n `102` status `ready` deltaP `21.1295` edge `0.0239` maxDD `-1.5919`
- `risk_on_high->fx_4h` score `0.1751` n `56` status `ready` deltaP `11.128` edge `0.0017` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1751` n `56` status `ready` deltaP `11.128` edge `0.0017` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1711` n `74` status `ready` deltaP `6.7689` edge `0.0004` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1462` n `194` status `ready` deltaP `7.8817` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2407` n `74` status `ready` deltaP `5.5511` edge `0.0307` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3488` n `74` status `ready` deltaP `-2.553` edge `-0.0005` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
