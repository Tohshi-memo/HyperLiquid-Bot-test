# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T18:07:33.816232+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9161`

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

- `news_risk_high->unknown_4h` score `786.8383` n `39` status `ready` deltaP `4.0455` edge `65.5501` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `234.0574` n `33` status `ready` deltaP `8.7075` edge `19.453` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.9976` n `33` status `ready` deltaP `2.9623` edge `16.4159` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `98.9446` n `39` status `ready` deltaP `-2.8312` edge `8.274` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5735` n `39` status `ready` deltaP `40.812` edge `0.3405` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1165` n `33` status `ready` deltaP `28.4159` edge `0.0933` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1076` n `39` status `ready` deltaP `24.3864` edge `0.0472` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5709` n `33` status `ready` deltaP `21.1059` edge `0.101` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1986` n `39` status `ready` deltaP `19.2308` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1438` n `33` status `ready` deltaP `19.6607` edge `0.038` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0328` n `33` status `ready` deltaP `16.2279` edge `0.0536` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.7003` n `39` status `ready` deltaP `13.8798` edge `0.0304` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4999` n `39` status `ready` deltaP `11.8187` edge `0.011` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2341` n `33` status `ready` deltaP `2.2637` edge `0.0435` maxDD `-0.7933`
- `market_context_high->fx_4h` score `0.1474` n `33` status `ready` deltaP `10.6061` edge `-0.0051` maxDD `-0.4031`
- `news_risk_high->crypto_major_4h` score `-0.2386` n `39` status `ready` deltaP `13.145` edge `0.0589` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2557` n `33` status `ready` deltaP `1.3291` edge `0.0114` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.4428` n `33` status `ready` deltaP `-12.246` edge `0.1018` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.444` n `39` status `ready` deltaP `-5.9804` edge `0.0057` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5377` n `33` status `ready` deltaP `-2.4497` edge `0.0028` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
