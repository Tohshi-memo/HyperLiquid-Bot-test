# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T10:22:25.132566+00:00`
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

- `risk_on_high->unknown_24h` score `761.5002` n `54` status `ready` deltaP `3.4722` edge `63.4352` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `761.5002` n `54` status `ready` deltaP `3.4722` edge `63.4352` maxDD `0.0`
- `market_context_high->unknown_24h` score `608.0334` n `239` status `ready` deltaP `3.4722` edge `50.6463` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.7323` n `54` status `ready` deltaP `4.2683` edge `19.8659` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.7323` n `54` status `ready` deltaP `4.2683` edge `19.8659` maxDD `0.0`
- `market_context_high->unknown_4h` score `151.9114` n `245` status `ready` deltaP `0.1867` edge `12.6753` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `76.9255` n `30` status `ready` deltaP `4.2683` edge `6.382` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.3494` n `54` status `ready` deltaP `-9.2371` edge `4.1177` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.3494` n `54` status `ready` deltaP `-9.2371` edge `4.1177` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.2247` n `245` status `ready` deltaP `-1.3308` edge `3.0546` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `20.9194` n `37` status `ready` deltaP `1.1733` edge `1.757` maxDD `-0.7229`
- `news_risk_high->crypto_alt_4h` score `9.1548` n `30` status `ready` deltaP `30.9146` edge `0.5834` maxDD `-1.1275`
- `news_risk_high->crypto_major_4h` score `7.3773` n `30` status `ready` deltaP `23.4857` edge `0.4842` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.7411` n `37` status `ready` deltaP `10.6571` edge `0.2076` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.4223` n `54` status `ready` deltaP `21.0648` edge `0.0142` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4223` n `54` status `ready` deltaP `21.0648` edge `0.0142` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.4059` n `30` status `ready` deltaP `29.3902` edge `0.0077` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `1.0672` n `37` status `ready` deltaP `2.2496` edge `0.1801` maxDD `-1.9957`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
