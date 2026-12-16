# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T14:07:27.446105+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9077`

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

- `news_risk_high->unknown_4h` score `783.8417` n `39` status `ready` deltaP `2.9784` edge `65.3075` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `195.7583` n `33` status `ready` deltaP `1.7647` edge `16.3206` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `79.0923` n `39` status `ready` deltaP `-2.8312` edge `6.6196` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7015` n `39` status `ready` deltaP `41.1592` edge `0.3546` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.975` n `33` status `ready` deltaP `27.9668` edge `0.0845` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0278` n `39` status `ready` deltaP `23.929` edge `0.0436` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1986` n `39` status `ready` deltaP `19.2308` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1547` n `33` status `ready` deltaP `19.6607` edge `0.0394` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.8349` n `39` status `ready` deltaP `15.2518` edge `0.0385` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5015` n `39` status `ready` deltaP `11.9684` edge `0.0102` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.141` n `33` status `ready` deltaP `2.2637` edge `0.0358` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.2541` n `33` status `ready` deltaP `1.4788` edge `0.0106` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.4331` n `39` status `ready` deltaP `-5.9804` edge `0.0071` maxDD `-0.1536`
- `news_risk_high->crypto_major_4h` score `-0.4403` n `39` status `ready` deltaP `12.5352` edge `0.0371` maxDD `-10.1694`
- `market_context_high->index_1h` score `-0.5159` n `33` status `ready` deltaP `-2.0006` edge `0.0026` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6288` n `39` status `ready` deltaP `-6.4295` edge `0.0009` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.6854` n `39` status `ready` deltaP `-1.3013` edge `-0.0005` maxDD `-0.1687`
- `market_context_high->crypto_major_1h` score `-0.9213` n `33` status `ready` deltaP `-1.2158` edge `-0.0008` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-1.046` n `33` status `ready` deltaP `-5.0309` edge `-0.0076` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.6724` n `39` status `ready` deltaP `-5.6618` edge `-0.0294` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
