# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T04:07:54.032417+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9020`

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

- `news_risk_high->unknown_4h` score `790.8197` n `39` status `ready` deltaP `3.8931` edge `65.8829` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `461.7598` n `39` status `ready` deltaP `-2.8312` edge `38.5086` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `238.0389` n `33` status `ready` deltaP `8.5551` edge `19.7858` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.6831` n `33` status `ready` deltaP `3.8605` edge `16.3837` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.9606` n `39` status `ready` deltaP `37.8606` edge `0.2816` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7939` n `33` status `ready` deltaP `27.2183` edge `0.0744` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7105` n `39` status `ready` deltaP `21.6425` edge `0.0324` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2618` n `39` status `ready` deltaP `19.8406` edge `0.0075` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1948` n `33` status `ready` deltaP `16.2279` edge `0.0853` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0075` n `33` status `ready` deltaP `17.7146` edge `0.0335` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.7747` n `33` status `ready` deltaP `13.484` edge `0.0388` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3683` n `39` status `ready` deltaP `9.8726` edge `0.0071` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.3242` n `39` status `ready` deltaP `9.0018` edge `0.0147` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1885` n `33` status `ready` deltaP `11.2159` edge `-0.0039` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0585` n `33` status `ready` deltaP `1.0661` edge `0.0271` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3873` n `33` status `ready` deltaP `-0.617` edge `0.0075` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5803` n `39` status `ready` deltaP `-7.9265` edge `0.0012` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5868` n `33` status `ready` deltaP `-3.1982` edge `0.0015` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.628` n `39` status `ready` deltaP `-6.4295` edge `0.001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7944` n `39` status `ready` deltaP `-2.4989` edge `-0.0016` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
