# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T08:22:43.680906+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8589`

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

- `news_risk_high->unknown_4h` score `850.474` n `39` status `ready` deltaP `4.8077` edge `70.848` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `624.7474` n `39` status `ready` deltaP `-2.8312` edge `52.0909` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `297.6932` n `33` status `ready` deltaP `9.4697` edge `24.7509` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `202.9373` n `33` status `ready` deltaP `4.9084` edge `16.8979` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.5138` n `39` status `ready` deltaP `34.9092` edge `0.244` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7651` n `33` status `ready` deltaP `27.368` edge `0.071` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4523` n `39` status `ready` deltaP `19.6608` edge `0.0241` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.3178` n `39` status `ready` deltaP `20.4503` edge `0.0081` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1239` n `33` status `ready` deltaP `15.4657` edge `0.0813` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0293` n `33` status `ready` deltaP `18.1637` edge `0.0333` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6069` n `33` status `ready` deltaP `11.5023` edge `0.0305` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2966` n `39` status `ready` deltaP `8.8247` edge `0.0049` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2534` n `39` status `ready` deltaP `8.2396` edge `0.0107` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.2249` n `33` status `ready` deltaP `11.8256` edge `-0.0033` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.2455` n `33` status `ready` deltaP `-0.1315` edge `0.0195` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4589` n `33` status `ready` deltaP `-1.6649` edge `0.0053` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5585` n `39` status `ready` deltaP `-7.4774` edge `0.001` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6365` n `39` status `ready` deltaP `-6.5792` edge `0.0009` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6397` n `33` status `ready` deltaP `-4.0964` edge `0.0007` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8759` n `39` status `ready` deltaP `-3.3971` edge `-0.0024` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
