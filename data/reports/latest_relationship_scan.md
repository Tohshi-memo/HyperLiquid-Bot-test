# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T16:52:30.485701+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11295`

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

- `news_risk_high->unknown_24h` score `637.5227` n `51` status `ready` deltaP `3.2986` edge `53.1049` maxDD `0.0`
- `risk_on_high->unknown_24h` score `587.9567` n `54` status `ready` deltaP `3.2986` edge `48.9744` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `587.9567` n `54` status `ready` deltaP `3.2986` edge `48.9744` maxDD `0.0`
- `market_context_high->unknown_24h` score `455.3075` n `235` status `ready` deltaP `3.2986` edge `37.9203` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.3496` n `54` status `ready` deltaP `5.6402` edge `14.1582` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.3496` n `54` status `ready` deltaP `5.6402` edge `14.1582` maxDD `0.0`
- `news_risk_high->unknown_4h` score `124.6416` n `55` status `ready` deltaP `5.6402` edge `10.3492` maxDD `0.0`
- `market_context_high->unknown_4h` score `83.5287` n `245` status `ready` deltaP `1.5586` edge `6.9676` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `52.9988` n `58` status `ready` deltaP `-2.865` edge `4.4572` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `37.1088` n `54` status `ready` deltaP `-7.5904` edge `3.17` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `37.1088` n `54` status `ready` deltaP `-7.5904` edge `3.17` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.9841` n `245` status `ready` deltaP `0.3159` edge `2.1069` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.5476` n `51` status `ready` deltaP `46.7218` edge `0.4107` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4609` n `54` status `ready` deltaP `65.2777` edge `0.1165` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4609` n `54` status `ready` deltaP `65.2777` edge `0.1165` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9537` n `51` status `ready` deltaP `34.4362` edge `0.141` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.4146` n `51` status `ready` deltaP `19.3423` edge `0.7121` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.2946` n `54` status `ready` deltaP `19.6928` edge `0.0127` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2946` n `54` status `ready` deltaP `19.6928` edge `0.0127` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.7957` n `58` status `ready` deltaP `11.847` edge `0.0044` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
