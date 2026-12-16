# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T15:22:44.762584+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9095`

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

- `news_risk_high->unknown_4h` score `783.8309` n `39` status `ready` deltaP `2.9784` edge `65.3066` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `279.6173` n `31` status `ready` deltaP `10.6707` edge `23.2303` maxDD `0.0`
- `market_context_high->unknown_1h` score `196.8058` n `33` status `ready` deltaP `2.5132` edge `16.4029` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `82.6059` n `39` status `ready` deltaP `-2.8312` edge `6.9124` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6707` n `39` status `ready` deltaP `40.9856` edge `0.3518` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1225` n `33` status `ready` deltaP `28.4159` edge `0.0938` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.978` n `39` status `ready` deltaP `23.4717` edge `0.0425` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.3842` n `31` status `ready` deltaP `19.4187` edge `0.0696` maxDD `-0.0615`
- `market_context_high->commodity_4h` score `1.3839` n `31` status `ready` deltaP `19.3696` edge `0.0886` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1998` n `39` status `ready` deltaP `19.2308` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1679` n `33` status `ready` deltaP `19.9601` edge `0.0391` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.7617` n `39` status `ready` deltaP `14.4896` edge `0.0342` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.524` n `39` status `ready` deltaP `12.2678` edge `0.0111` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2837` n `33` status `ready` deltaP `2.7128` edge `0.0447` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.0067` n `31` status `ready` deltaP `8.0645` edge `-0.0062` maxDD `-0.4031`
- `market_context_high->equity_4h` score `-0.1279` n `31` status `ready` deltaP `-10.7051` edge `0.132` maxDD `-1.4961`
- `market_context_high->metal_1h` score `-0.2315` n `33` status `ready` deltaP `1.7782` edge `0.0115` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.351` n `39` status `ready` deltaP `12.9925` edge `0.0455` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4198` n `39` status `ready` deltaP `-5.681` edge `0.0068` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.4957` n `33` status `ready` deltaP `-1.7012` edge `0.0032` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
