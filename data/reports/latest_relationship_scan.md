# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T03:22:24.357891+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8956`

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

- `news_risk_high->unknown_4h` score `790.2116` n `39` status `ready` deltaP `4.1979` edge `65.8302` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `425.6158` n `39` status `ready` deltaP `-2.8312` edge `35.4966` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.4308` n `33` status `ready` deltaP `8.8599` edge `19.7331` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.6759` n `33` status `ready` deltaP `3.8605` edge `16.3831` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.0329` n `39` status `ready` deltaP `38.3814` edge `0.2874` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7915` n `33` status `ready` deltaP `27.2183` edge `0.0742` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7638` n `39` status `ready` deltaP `22.0998` edge `0.0338` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2728` n `39` status `ready` deltaP `19.993` edge `0.0074` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2349` n `33` status `ready` deltaP `16.6852` edge `0.0874` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0098` n `33` status `ready` deltaP `17.7146` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8094` n `33` status `ready` deltaP `13.9413` edge `0.0402` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3683` n `39` status `ready` deltaP `9.8726` edge `0.0071` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.3644` n `39` status `ready` deltaP `9.4591` edge `0.0168` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1956` n `33` status `ready` deltaP `11.3683` edge `-0.004` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.11` n `33` status `ready` deltaP `0.617` edge `0.0258` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3873` n `33` status `ready` deltaP `-0.617` edge `0.0075` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.578` n `39` status `ready` deltaP `-7.9265` edge `0.0015` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6046` n `39` status `ready` deltaP `-5.9804` edge `0.001` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6117` n `33` status `ready` deltaP `-3.6473` edge `0.0013` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8327` n `39` status `ready` deltaP `-2.948` edge `-0.0018` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
