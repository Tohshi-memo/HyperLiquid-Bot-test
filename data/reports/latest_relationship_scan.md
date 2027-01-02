# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T10:12:36.682973+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11104`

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

- `risk_on_high->unknown_24h` score `758.3094` n `54` status `ready` deltaP `3.4722` edge `63.1693` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `758.3094` n `54` status `ready` deltaP `3.4722` edge `63.1693` maxDD `0.0`
- `market_context_high->unknown_24h` score `610.0842` n `238` status `ready` deltaP `3.4722` edge `50.8172` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.5763` n `54` status `ready` deltaP `4.2683` edge `19.8529` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.5763` n `54` status `ready` deltaP `4.2683` edge `19.8529` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.7554` n `245` status `ready` deltaP `0.1867` edge `12.6623` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `80.1847` n `30` status `ready` deltaP `4.2683` edge `6.6536` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.0998` n `54` status `ready` deltaP `-9.2371` edge `4.0969` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.0998` n `54` status `ready` deltaP `-9.2371` edge `4.0969` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `35.9751` n `245` status `ready` deltaP `-1.3308` edge `3.0338` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `25.183` n `37` status `ready` deltaP `1.1733` edge `2.1123` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `9.7532` n `30` status `ready` deltaP `34.0955` edge `0.602` maxDD `-0.656`
- `news_risk_high->crypto_major_4h` score `7.4961` n `30` status `ready` deltaP `23.4857` edge `0.4941` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5344` n `54` status `ready` deltaP `65.9722` edge `0.118` maxDD `-0.0622`
- `news_risk_high->metal_4h` score `1.5792` n `30` status `ready` deltaP `32.5711` edge `0.0087` maxDD `-0.5375`
- `news_risk_high->crypto_major_1h` score `1.5272` n `37` status `ready` deltaP `8.1041` edge `0.1972` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4101` n `54` status `ready` deltaP `20.9124` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4101` n `54` status `ready` deltaP `20.9124` edge `0.0142` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.0332` n `37` status `ready` deltaP `2.2496` edge `0.1753` maxDD `-1.9604`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
