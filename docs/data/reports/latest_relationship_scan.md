# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T16:52:48.892806+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9143`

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

- `news_risk_high->unknown_4h` score `785.6313` n `39` status `ready` deltaP `3.2833` edge `65.4546` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `233.2417` n `33` status `ready` deltaP `7.9453` edge `19.3901` maxDD `-0.1676`
- `market_context_high->unknown_1h` score `196.7229` n `33` status `ready` deltaP `2.9623` edge `16.393` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `91.0275` n `39` status `ready` deltaP `-2.8312` edge `7.6142` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6172` n `39` status `ready` deltaP `40.812` edge `0.3461` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1189` n `33` status `ready` deltaP `28.4159` edge `0.0935` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9926` n `39` status `ready` deltaP `23.6242` edge `0.0427` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.563` n `33` status `ready` deltaP `20.9535` edge `0.101` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1596` n `39` status `ready` deltaP `18.7735` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1368` n `33` status `ready` deltaP `19.511` edge `0.0381` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9581` n `33` status `ready` deltaP `15.4657` edge `0.0491` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6924` n `39` status `ready` deltaP `13.7274` edge `0.0304` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5272` n `39` status `ready` deltaP `12.2678` edge `0.0115` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2873` n `33` status `ready` deltaP `2.5631` edge `0.046` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1221` n `33` status `ready` deltaP `10.1488` edge `-0.0053` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2284` n `33` status `ready` deltaP `1.7782` edge `0.0119` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3354` n `39` status `ready` deltaP `12.9925` edge `0.0475` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.451` n `39` status `ready` deltaP `-6.1301` edge `0.0058` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5113` n `33` status `ready` deltaP `-2.0006` edge `0.0032` maxDD `-0.0993`
- `market_context_high->equity_4h` score `-0.5557` n `33` status `ready` deltaP `-12.8557` edge `0.0915` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
