# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T07:37:26.793522+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9082`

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

- `news_risk_high->unknown_4h` score `847.3702` n `39` status `ready` deltaP `4.3504` edge `70.5924` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `621.535` n `39` status `ready` deltaP `-2.8312` edge `51.8232` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `294.5894` n `33` status `ready` deltaP `9.0124` edge `24.4953` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `202.8893` n `33` status `ready` deltaP `4.7587` edge `16.8949` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.5916` n `39` status `ready` deltaP `35.43` edge `0.2505` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7999` n `33` status `ready` deltaP `27.368` edge `0.0739` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4511` n `39` status `ready` deltaP `19.6608` edge `0.024` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.291` n `39` status `ready` deltaP `20.1454` edge `0.0079` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.0892` n `33` status `ready` deltaP `15.0084` edge `0.0799` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.03` n `33` status `ready` deltaP `18.1637` edge `0.0334` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6061` n `33` status `ready` deltaP `11.5023` edge `0.0304` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2982` n `39` status `ready` deltaP `8.8247` edge `0.0051` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2187` n `39` status `ready` deltaP `7.7823` edge `0.0093` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.2075` n `33` status `ready` deltaP `11.5207` edge `-0.0035` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.2023` n `33` status `ready` deltaP `0.0182` edge `0.0221` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4574` n `33` status `ready` deltaP `-1.6649` edge `0.0055` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5577` n `39` status `ready` deltaP `-7.4774` edge `0.0011` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6194` n `39` status `ready` deltaP `-6.2798` edge `0.0011` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.621` n `33` status `ready` deltaP `-3.797` edge `0.0011` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8471` n `39` status `ready` deltaP `-3.0977` edge `-0.002` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
