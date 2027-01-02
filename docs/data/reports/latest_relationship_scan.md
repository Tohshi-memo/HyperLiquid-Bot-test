# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T12:22:30.876142+00:00`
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

- `risk_on_high->unknown_24h` score `780.6282` n `54` status `ready` deltaP `3.4722` edge `65.0292` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `780.6282` n `54` status `ready` deltaP `3.4722` edge `65.0292` maxDD `0.0`
- `market_context_high->unknown_24h` score `596.5962` n `245` status `ready` deltaP `3.4722` edge `49.6932` maxDD `0.0`
- `risk_on_high->unknown_4h` score `238.9627` n `54` status `ready` deltaP `4.2683` edge `19.8851` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `238.9627` n `54` status `ready` deltaP `4.2683` edge `19.8851` maxDD `0.0`
- `market_context_high->unknown_4h` score `152.1418` n `245` status `ready` deltaP `0.1867` edge `12.6945` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `48.5727` n `54` status `ready` deltaP `-9.5365` edge `4.1383` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.5727` n `54` status `ready` deltaP `-9.5365` edge `4.1383` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.448` n `245` status `ready` deltaP `-1.6302` edge `3.0752` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `17.3034` n `37` status `ready` deltaP `6.2793` edge `1.4052` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.538` n `54` status `ready` deltaP `65.9722` edge `0.1183` maxDD `-0.0622`
- `news_risk_high->crypto_major_1h` score `2.9839` n `37` status `ready` deltaP `15.7631` edge `0.199` maxDD `-2.101`
- `risk_on_high->fx_4h` score `1.5113` n `54` status `ready` deltaP `22.1319` edge `0.0145` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5113` n `54` status `ready` deltaP `22.1319` edge `0.0145` maxDD `-0.2218`
- `news_risk_high->crypto_alt_1h` score `1.4325` n `37` status `ready` deltaP `7.3556` edge `0.1929` maxDD `-1.9957`
- `news_risk_high->metal_1h` score `0.9182` n `37` status `ready` deltaP `11.8547` edge `0.0283` maxDD `-0.1318`
- `risk_on_high->fx_1h` score `0.0269` n `54` status `ready` deltaP `7.1468` edge `0.0032` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.0269` n `54` status `ready` deltaP `7.1468` edge `0.0032` maxDD `-0.1253`
- `news_risk_high->commodity_1h` score `-0.0858` n `37` status `ready` deltaP `0.9023` edge `0.0386` maxDD `-1.1156`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
