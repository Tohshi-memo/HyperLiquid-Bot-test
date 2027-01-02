# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T13:07:36.997346+00:00`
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

- `risk_on_high->unknown_24h` score `782.9982` n `54` status `ready` deltaP `3.4722` edge `65.2267` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `782.9982` n `54` status `ready` deltaP `3.4722` edge `65.2267` maxDD `0.0`
- `market_context_high->unknown_24h` score `598.9662` n `245` status `ready` deltaP `3.4722` edge `49.8907` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.5455` n `54` status `ready` deltaP `4.2683` edge `19.767` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.5455` n `54` status `ready` deltaP `4.2683` edge `19.767` maxDD `0.0`
- `market_context_high->unknown_4h` score `150.7246` n `245` status `ready` deltaP `0.1867` edge `12.5764` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.3855` n `54` status `ready` deltaP `-9.5365` edge `4.1227` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.3855` n `54` status `ready` deltaP `-9.5365` edge `4.1227` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.2608` n `245` status `ready` deltaP `-1.6302` edge `3.0596` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `18.6687` n `38` status `ready` deltaP `6.3504` edge `1.5185` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.5543` n `54` status `ready` deltaP `66.1458` edge `0.1185` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5543` n `54` status `ready` deltaP `66.1458` edge `0.1185` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.5439` n `38` status `ready` deltaP `11.7239` edge `0.1752` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.5259` n `54` status `ready` deltaP `22.2843` edge `0.0147` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5259` n `54` status `ready` deltaP `22.2843` edge `0.0147` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.3073` n `38` status `ready` deltaP `6.0117` edge `0.1858` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.5981` n `38` status `ready` deltaP `7.9578` edge `0.0276` maxDD `-0.1318`
- `news_risk_high->commodity_1h` score `0.152` n `38` status `ready` deltaP `4.6644` edge `0.044` maxDD `-1.1156`
- `risk_on_high->fx_1h` score `0.0354` n `54` status `ready` deltaP `7.2965` edge `0.0033` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0354` n `54` status `ready` deltaP `7.2965` edge `0.0033` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
