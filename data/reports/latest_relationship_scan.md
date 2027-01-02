# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T13:52:48.415337+00:00`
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

- `risk_on_high->unknown_24h` score `784.2479` n `54` status `ready` deltaP `3.2986` edge `65.332` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `784.2479` n `54` status `ready` deltaP `3.2986` edge `65.332` maxDD `0.0`
- `market_context_high->unknown_24h` score `600.2159` n `245` status `ready` deltaP `3.2986` edge `49.996` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.0701` n `54` status `ready` deltaP `4.1159` edge `19.7284` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.0701` n `54` status `ready` deltaP `4.1159` edge `19.7284` maxDD `0.0`
- `market_context_high->unknown_4h` score `150.2492` n `245` status `ready` deltaP `0.0343` edge `12.5378` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.2055` n `54` status `ready` deltaP `-9.5365` edge `4.1077` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.2055` n `54` status `ready` deltaP `-9.5365` edge `4.1077` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.0808` n `245` status `ready` deltaP `-1.6302` edge `3.0446` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `13.6681` n `41` status `ready` deltaP `6.543` edge `1.1005` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.5984` n `54` status `ready` deltaP `66.6666` edge `0.1187` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5984` n `54` status `ready` deltaP `66.6666` edge `0.1187` maxDD `-0.0622`
- `risk_on_high->fx_4h` score `1.5637` n `54` status `ready` deltaP `22.7416` edge `0.0148` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5637` n `54` status `ready` deltaP `22.7416` edge `0.0148` maxDD `-0.2218`
- `news_risk_high->crypto_major_1h` score `1.5056` n `41` status `ready` deltaP `12.3229` edge `0.1663` maxDD `-2.101`
- `news_risk_high->crypto_alt_1h` score `1.2882` n `41` status `ready` deltaP `6.9958` edge `0.1768` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.8551` n `41` status `ready` deltaP `11.2312` edge `0.0272` maxDD `-0.1318`
- `risk_on_high->fx_1h` score `0.0604` n `54` status `ready` deltaP `7.7456` edge `0.0035` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0604` n `54` status `ready` deltaP `7.7456` edge `0.0035` maxDD `-0.1253`
- `news_risk_high->commodity_1h` score `0.0327` n `41` status `ready` deltaP `2.91` edge `0.0404` maxDD `-1.1156`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
