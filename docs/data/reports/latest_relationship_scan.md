# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T13:37:30.180245+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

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

- `risk_on_high->unknown_24h` score `790.6554` n `54` status `ready` deltaP `3.4722` edge `65.8648` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `790.6554` n `54` status `ready` deltaP `3.4722` edge `65.8648` maxDD `0.0`
- `market_context_high->unknown_24h` score `606.6234` n `245` status `ready` deltaP `3.4722` edge `50.5288` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.2587` n `54` status `ready` deltaP `4.2683` edge `19.7431` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.2587` n `54` status `ready` deltaP `4.2683` edge `19.7431` maxDD `0.0`
- `market_context_high->unknown_4h` score `150.4378` n `245` status `ready` deltaP `0.1867` edge `12.5525` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.2139` n `54` status `ready` deltaP `-9.5365` edge `4.1084` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.2139` n `54` status `ready` deltaP `-9.5365` edge `4.1084` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.0892` n `245` status `ready` deltaP `-1.6302` edge `3.0453` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `15.7512` n `40` status `ready` deltaP `6.482` edge `1.2745` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.5833` n `54` status `ready` deltaP `66.493` edge `0.1186` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5833` n `54` status `ready` deltaP `66.493` edge `0.1186` maxDD `-0.0622`
- `risk_on_high->fx_4h` score `1.5515` n `54` status `ready` deltaP `22.5892` edge `0.0148` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5515` n `54` status `ready` deltaP `22.5892` edge `0.0148` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.4697` n `40` status `ready` deltaP `11.3473` edge `0.1682` maxDD `-2.101`
- `news_risk_high->crypto_alt_1h` score `1.2319` n `40` status `ready` deltaP `5.8982` edge `0.1769` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.7746` n `40` status `ready` deltaP `10.1946` edge `0.0274` maxDD `-0.1318`
- `news_risk_high->commodity_1h` score `0.1165` n `40` status `ready` deltaP `4.2515` edge `0.0422` maxDD `-1.1156`
- `risk_on_high->fx_1h` score `0.0518` n `54` status `ready` deltaP `7.5959` edge `0.0034` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0518` n `54` status `ready` deltaP `7.5959` edge `0.0034` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
