# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T14:22:58.276677+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9093`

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

- `news_risk_high->unknown_4h` score `783.8357` n `39` status `ready` deltaP `2.9784` edge `65.307` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `196.6847` n `33` status `ready` deltaP `1.9144` edge `16.3968` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `79.8243` n `39` status `ready` deltaP `-2.8312` edge `6.6806` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6968` n `39` status `ready` deltaP `41.1592` edge `0.354` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0205` n `33` status `ready` deltaP `28.1165` edge `0.0873` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0144` n `39` status `ready` deltaP `23.7766` edge `0.0435` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1998` n `39` status `ready` deltaP `19.2308` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1656` n `33` status `ready` deltaP `19.8104` edge `0.0398` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.8207` n `39` status `ready` deltaP `15.0993` edge `0.0377` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5022` n `39` status `ready` deltaP `11.9684` edge `0.0103` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.1746` n `33` status `ready` deltaP `2.2637` edge `0.0386` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.2533` n `33` status `ready` deltaP `1.4788` edge `0.0107` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.4105` n `39` status `ready` deltaP `12.6877` edge `0.0399` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4222` n `39` status `ready` deltaP `-5.8307` edge `0.0075` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5144` n `33` status `ready` deltaP `-2.0006` edge `0.0028` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6373` n `39` status `ready` deltaP `-6.5792` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.683` n `39` status `ready` deltaP `-1.3013` edge `-0.0003` maxDD `-0.1687`
- `market_context_high->crypto_major_1h` score `-0.8589` n `33` status `ready` deltaP `-1.0661` edge `0.0034` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-1.0592` n `33` status `ready` deltaP `-5.1806` edge `-0.0077` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.6388` n `39` status `ready` deltaP `-5.6618` edge `-0.0266` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
