# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T02:52:27.964456+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8936`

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

- `news_risk_high->unknown_4h` score `790.2668` n `39` status `ready` deltaP `4.1979` edge `65.8348` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `401.629` n `39` status `ready` deltaP `-2.8312` edge `33.4977` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.486` n `33` status `ready` deltaP `8.8599` edge `19.7377` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.6075` n `33` status `ready` deltaP `3.5611` edge `16.3794` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.0814` n `39` status `ready` deltaP `38.7287` edge `0.2913` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8059` n `33` status `ready` deltaP `27.2183` edge `0.0754` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7698` n `39` status `ready` deltaP `22.0998` edge `0.0343` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2601` n `33` status `ready` deltaP `16.9901` edge `0.0886` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2472` n `39` status `ready` deltaP `19.6881` edge `0.0073` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0215` n `33` status `ready` deltaP `17.8643` edge `0.0343` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8133` n `33` status `ready` deltaP `13.9413` edge `0.0407` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3896` n `39` status `ready` deltaP `9.764` edge `0.018` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3675` n `39` status `ready` deltaP `9.8726` edge `0.007` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.179` n `33` status `ready` deltaP `11.0634` edge `-0.0041` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.128` n `33` status `ready` deltaP `0.4673` edge `0.0253` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3881` n `33` status `ready` deltaP `-0.617` edge `0.0074` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5663` n `39` status `ready` deltaP `-7.7768` edge `0.002` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6046` n `39` status `ready` deltaP `-5.9804` edge `0.001` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6203` n `33` status `ready` deltaP `-3.797` edge `0.0012` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8459` n `39` status `ready` deltaP `-3.0977` edge `-0.0019` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
