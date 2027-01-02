# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T11:22:27.164944+00:00`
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

- `risk_on_high->unknown_24h` score `774.2586` n `54` status `ready` deltaP `3.4722` edge `64.4984` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `774.2586` n `54` status `ready` deltaP `3.4722` edge `64.4984` maxDD `0.0`
- `market_context_high->unknown_24h` score `600.2538` n `243` status `ready` deltaP `3.4722` edge `49.998` maxDD `0.0`
- `risk_on_high->unknown_4h` score `239.0047` n `54` status `ready` deltaP `4.2683` edge `19.8886` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `239.0047` n `54` status `ready` deltaP `4.2683` edge `19.8886` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.1838` n `245` status `ready` deltaP `0.1867` edge `12.698` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `71.2291` n `30` status `ready` deltaP `4.2683` edge `5.9073` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.659` n `54` status `ready` deltaP `-9.0874` edge `4.1425` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.659` n `54` status `ready` deltaP `-9.0874` edge `4.1425` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.5343` n `245` status `ready` deltaP `-1.1811` edge `3.0794` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `15.6284` n `37` status `ready` deltaP `-1.3797` edge `1.3331` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `8.4993` n `30` status `ready` deltaP `27.7338` edge `0.5558` maxDD `-1.26`
- `news_risk_high->crypto_major_4h` score `6.5853` n `30` status `ready` deltaP `23.4857` edge `0.4182` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.5219` n `37` status `ready` deltaP `10.6571` edge `0.1795` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4735` n `54` status `ready` deltaP `21.6746` edge `0.0144` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4735` n `54` status `ready` deltaP `21.6746` edge `0.0144` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.3184` n `30` status `ready` deltaP `19.8476` edge `0.0051` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `1.2842` n `37` status `ready` deltaP `4.8026` edge `0.1909` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
