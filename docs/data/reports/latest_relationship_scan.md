# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T14:52:45.990642+00:00`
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

- `news_risk_high->unknown_4h` score `783.7637` n `39` status `ready` deltaP `2.9784` edge `65.301` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `305.8253` n `30` status `ready` deltaP `10.6707` edge `25.4143` maxDD `0.0`
- `market_context_high->unknown_1h` score `196.7518` n `33` status `ready` deltaP `2.2138` edge `16.4004` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `81.2859` n `39` status `ready` deltaP `-2.8312` edge `6.8024` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.689` n `39` status `ready` deltaP `41.1592` edge `0.353` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1105` n `33` status `ready` deltaP `28.4159` edge `0.0928` maxDD `-0.8425`
- `market_context_high->metal_4h` score `2.3569` n `30` status `ready` deltaP `21.6768` edge `0.0735` maxDD `-0.0615`
- `news_risk_high->metal_4h` score `1.9876` n `39` status `ready` deltaP `23.4717` edge `0.0433` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2788` n `30` status `ready` deltaP `18.3841` edge `0.0817` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.201` n `39` status `ready` deltaP `19.2308` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1734` n `33` status `ready` deltaP `19.9601` edge `0.0398` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.7908` n `39` status `ready` deltaP `14.7944` edge `0.0359` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5139` n `39` status `ready` deltaP `12.1181` edge `0.0108` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.243` n `33` status `ready` deltaP `2.4134` edge `0.0433` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1533` n `30` status `ready` deltaP `10.0` edge `-0.005` maxDD `-0.3613`
- `market_context_high->metal_1h` score `-0.2417` n `33` status `ready` deltaP `1.6285` edge `0.0112` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3494` n `39` status `ready` deltaP `12.9925` edge `0.0457` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.4058` n `30` status `ready` deltaP `-12.7033` edge `0.1097` maxDD `-1.4961`
- `news_risk_high->commodity_1h` score `-0.4144` n `39` status `ready` deltaP `-5.681` edge `0.0075` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5035` n `33` status `ready` deltaP `-1.8509` edge `0.0032` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
