# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T04:37:34.520428+00:00`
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

- `news_risk_high->unknown_24h` score `747.1692` n `74` status `ready` deltaP `2.4306` edge `62.2479` maxDD `0.0`
- `market_context_high->unknown_24h` score `357.4772` n `100` status `ready` deltaP `1.4306` edge `29.7846` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `174.3756` n `54` status `ready` deltaP `11.2805` edge `14.4561` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `174.3756` n `54` status `ready` deltaP `11.2805` edge `14.4561` maxDD `0.0`
- `market_context_high->unknown_4h` score `95.3225` n `180` status `ready` deltaP `6.2805` edge `7.9106` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `2.9966` n `74` status `ready` deltaP `-4.1066` edge `0.3047` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.114` n `74` status `ready` deltaP `19.2526` edge `0.0077` maxDD `-0.4576`
- `market_context_high->equity_24h` score `1.0422` n `100` status `ready` deltaP `16.1389` edge `0.3303` maxDD `-17.009`
- `news_risk_high->metal_24h` score `0.7864` n `74` status `ready` deltaP `22.0392` edge `-0.0403` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5814` n `74` status `ready` deltaP `10.9605` edge `0.0012` maxDD `-0.0655`
- `market_context_high->index_24h` score `0.5184` n `100` status `ready` deltaP `22.4236` edge `0.0261` maxDD `-1.397`
- `news_risk_high->fx_4h` score `0.502` n `74` status `ready` deltaP `14.8442` edge `0.0008` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.3056` n `54` status `ready` deltaP `13.4428` edge `0.003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.3056` n `54` status `ready` deltaP `13.4428` edge `0.003` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1827` n `74` status `ready` deltaP `6.9186` edge `0.0009` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1297` n `192` status `ready` deltaP `8.1836` edge `0.0004` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.174` n `58` status `ready` deltaP `3.598` edge `0.0011` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.174` n `58` status `ready` deltaP `3.598` edge `0.0011` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2407` n `74` status `ready` deltaP `5.5511` edge `0.0307` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.366` n `74` status `ready` deltaP `-2.8524` edge `-0.0007` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
