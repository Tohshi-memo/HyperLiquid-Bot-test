# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T22:22:28.948571+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8976`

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

- `news_risk_high->unknown_4h` score `789.926` n `39` status `ready` deltaP `4.1979` edge `65.8064` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.1452` n `33` status `ready` deltaP `8.8599` edge `19.7093` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.0508` n `33` status `ready` deltaP `3.112` edge `16.336` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `186.7846` n `39` status `ready` deltaP `-2.8312` edge `15.594` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4058` n `39` status `ready` deltaP `40.812` edge `0.319` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0193` n `33` status `ready` deltaP `28.1165` edge `0.0872` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.053` n `39` status `ready` deltaP `23.929` edge `0.0457` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4258` n `33` status `ready` deltaP `19.2766` edge `0.0946` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2266` n `39` status `ready` deltaP `19.5357` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0721` n `33` status `ready` deltaP `18.4631` edge `0.0368` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9973` n `33` status `ready` deltaP `15.7705` edge `0.0521` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5553` n `39` status `ready` deltaP `12.0505` edge `0.024` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4657` n `39` status `ready` deltaP `11.0702` edge `0.0116` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1656` n `33` status `ready` deltaP `10.911` edge `-0.0048` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.149` n `33` status `ready` deltaP `1.5152` edge `0.0414` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2899` n `33` status `ready` deltaP `0.5806` edge `0.012` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.4727` n `39` status `ready` deltaP `12.0779` edge `0.036` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.5156` n `39` status `ready` deltaP `-7.178` edge `0.0045` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.572` n `33` status `ready` deltaP `-3.0485` edge `0.0024` maxDD `-0.0993`
- `market_context_high->equity_4h` score `-0.5734` n `33` status `ready` deltaP `-12.7033` edge `0.0881` maxDD `-1.4873`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
