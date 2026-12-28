# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T05:22:58.265333+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12157`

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

- `news_risk_high->unknown_24h` score `729.1176` n `74` status `ready` deltaP `2.4306` edge `60.7436` maxDD `0.0`
- `market_context_high->unknown_24h` score `410.7979` n `103` status `ready` deltaP `1.4597` edge `34.2278` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `148.2816` n `57` status `ready` deltaP `11.2805` edge `12.2816` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `148.2816` n `57` status `ready` deltaP `11.2805` edge `12.2816` maxDD `0.0`
- `market_context_high->unknown_4h` score `88.3342` n `183` status `ready` deltaP `6.3625` edge `7.3277` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.0482` n `74` status `ready` deltaP `-3.9569` edge `0.308` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.108` n `74` status `ready` deltaP `19.2526` edge `0.0072` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7648` n `74` status `ready` deltaP `22.0392` edge `-0.0421` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.502` n `74` status `ready` deltaP `14.8442` edge `0.0008` maxDD `-0.3012`
- `market_context_high->equity_24h` score `0.4799` n `103` status `ready` deltaP `14.0709` edge `0.2845` maxDD `-17.009`
- `market_context_high->index_24h` score `0.2633` n `103` status `ready` deltaP `20.5013` edge `0.0226` maxDD `-1.7079`
- `news_risk_high->metal_1h` score `0.1602` n `74` status `ready` deltaP `6.6192` edge `0.0` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.1134` n `57` status `ready` deltaP `10.0315` edge `0.0011` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1134` n `57` status `ready` deltaP `10.0315` edge `0.0011` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.1546` n `195` status `ready` deltaP `7.7353` edge `0.0002` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2531` n `74` status `ready` deltaP `5.4014` edge `0.0301` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3403` n `74` status `ready` deltaP `-2.4033` edge `-0.0004` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
