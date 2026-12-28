# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T04:22:37.514636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12070`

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

- `news_risk_high->unknown_24h` score `750.4308` n `74` status `ready` deltaP `2.4306` edge `62.5197` maxDD `0.0`
- `market_context_high->unknown_24h` score `352.0871` n `99` status `ready` deltaP `1.4205` edge `29.3355` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `184.4196` n `53` status `ready` deltaP `11.2805` edge `15.2931` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `184.4196` n `53` status `ready` deltaP `11.2805` edge `15.2931` maxDD `0.0`
- `market_context_high->unknown_4h` score `97.8666` n `179` status `ready` deltaP `6.2526` edge `8.1228` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.0074` n `74` status `ready` deltaP `-4.1066` edge `0.3056` maxDD `-1.2083`
- `market_context_high->equity_24h` score `1.2181` n `99` status `ready` deltaP `16.8561` edge `0.3439` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.114` n `74` status `ready` deltaP `19.2526` edge `0.0077` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.79` n `74` status `ready` deltaP `22.0392` edge `-0.04` maxDD `-0.2877`
- `market_context_high->index_24h` score `0.6036` n `99` status `ready` deltaP `23.0903` edge `0.0272` maxDD `-1.2997`
- `news_risk_high->fx_1h` score `0.5934` n `74` status `ready` deltaP `11.1102` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5032` n `74` status `ready` deltaP `14.8442` edge `0.0009` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.3716` n `53` status `ready` deltaP `14.6657` edge `0.0033` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3716` n `53` status `ready` deltaP `14.6657` edge `0.0033` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `6.9186` edge `0.0009` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1216` n `191` status `ready` deltaP `8.3393` edge `0.0004` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1663` n `58` status `ready` deltaP `3.7477` edge `0.0011` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1663` n `58` status `ready` deltaP `3.7477` edge `0.0011` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2531` n `74` status `ready` deltaP `5.4014` edge `0.0301` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3745` n `74` status `ready` deltaP `-3.0021` edge `-0.0008` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
