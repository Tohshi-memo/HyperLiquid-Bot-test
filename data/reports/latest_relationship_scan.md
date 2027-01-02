# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T12:07:26.021148+00:00`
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

- `risk_on_high->unknown_24h` score `780.633` n `54` status `ready` deltaP `3.4722` edge `65.0296` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `780.633` n `54` status `ready` deltaP `3.4722` edge `65.0296` maxDD `0.0`
- `market_context_high->unknown_24h` score `596.601` n `245` status `ready` deltaP `3.4722` edge `49.6936` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.9135` n `54` status `ready` deltaP `4.2683` edge `19.881` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.9135` n `54` status `ready` deltaP `4.2683` edge `19.881` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.0926` n `245` status `ready` deltaP `0.1867` edge `12.6904` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.5739` n `54` status `ready` deltaP `-9.5365` edge `4.1384` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.5739` n `54` status `ready` deltaP `-9.5365` edge `4.1384` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.4492` n `245` status `ready` deltaP `-1.6302` edge `3.0753` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.2842` n `37` status `ready` deltaP `6.2793` edge `1.4036` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.7818` n `37` status `ready` deltaP `13.2101` edge `0.1958` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.5113` n `54` status `ready` deltaP `22.1319` edge `0.0145` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5113` n `54` status `ready` deltaP `22.1319` edge `0.0145` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.2623` n `37` status `ready` deltaP `4.8026` edge `0.1881` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.7128` n `37` status `ready` deltaP `9.3017` edge `0.0282` maxDD `-0.1318`
- `risk_on_high->fx_1h` score `0.0354` n `54` status `ready` deltaP `7.2965` edge `0.0033` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0354` n `54` status `ready` deltaP `7.2965` edge `0.0033` maxDD `-0.1253`
- `news_risk_high->commodity_1h` score `-0.2497` n `37` status `ready` deltaP `-1.6508` edge `0.0346` maxDD `-1.1156`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
