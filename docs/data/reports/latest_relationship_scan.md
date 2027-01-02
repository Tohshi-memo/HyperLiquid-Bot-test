# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T12:52:27.489677+00:00`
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

- `risk_on_high->unknown_24h` score `784.4454` n `54` status `ready` deltaP `3.4722` edge `65.3473` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `784.4454` n `54` status `ready` deltaP `3.4722` edge `65.3473` maxDD `0.0`
- `market_context_high->unknown_24h` score `600.4134` n `245` status `ready` deltaP `3.4722` edge `50.0113` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.8823` n `54` status `ready` deltaP `4.2683` edge `19.8784` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.8823` n `54` status `ready` deltaP `4.2683` edge `19.8784` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.0614` n `245` status `ready` deltaP `0.1867` edge `12.6878` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.4599` n `54` status `ready` deltaP `-9.5365` edge `4.1289` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.4599` n `54` status `ready` deltaP `-9.5365` edge `4.1289` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.3352` n `245` status `ready` deltaP `-1.6302` edge `3.0658` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `19.2378` n `37` status `ready` deltaP `6.2793` edge `1.5664` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `1.703` n `37` status `ready` deltaP `13.2101` edge `0.1857` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.5125` n `54` status `ready` deltaP `22.1319` edge `0.0146` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5125` n `54` status `ready` deltaP `22.1319` edge `0.0146` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.4536` n `37` status `ready` deltaP `7.3556` edge `0.1956` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.7152` n `37` status `ready` deltaP `9.3017` edge `0.0284` maxDD `-0.1318`
- `news_risk_high->commodity_1h` score `0.0688` n `37` status `ready` deltaP `3.4553` edge `0.0414` maxDD `-1.1156`
- `risk_on_high->fx_1h` score `0.0269` n `54` status `ready` deltaP `7.1468` edge `0.0032` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0269` n `54` status `ready` deltaP `7.1468` edge `0.0032` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
