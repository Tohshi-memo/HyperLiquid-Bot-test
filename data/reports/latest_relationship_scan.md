# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T03:52:27.253278+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9030`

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

- `news_risk_high->unknown_4h` score `790.8919` n `39` status `ready` deltaP `4.0455` edge `65.8879` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `449.695` n `39` status `ready` deltaP `-2.8312` edge `37.5032` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `238.111` n `33` status `ready` deltaP `8.7075` edge `19.7908` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.6783` n `33` status `ready` deltaP `3.8605` edge `16.3833` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.9852` n `39` status `ready` deltaP `38.0342` edge `0.2836` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7903` n `33` status `ready` deltaP `27.2183` edge `0.0741` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7299` n `39` status `ready` deltaP `21.7949` edge `0.033` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.274` n `39` status `ready` deltaP `19.993` edge `0.0075` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2082` n `33` status `ready` deltaP `16.3803` edge `0.086` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0075` n `33` status `ready` deltaP `17.7146` edge `0.0335` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.7873` n `33` status `ready` deltaP `13.6364` edge `0.0394` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3675` n `39` status `ready` deltaP `9.8726` edge `0.007` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.3376` n `39` status `ready` deltaP `9.1542` edge `0.0154` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1964` n `33` status `ready` deltaP `11.3683` edge `-0.0039` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0753` n `33` status `ready` deltaP `0.9164` edge `0.0267` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3881` n `33` status `ready` deltaP `-0.617` edge `0.0074` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5803` n `39` status `ready` deltaP `-7.9265` edge `0.0012` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5946` n `33` status `ready` deltaP `-3.3479` edge `0.0015` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6202` n `39` status `ready` deltaP `-6.2798` edge `0.001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8064` n `39` status `ready` deltaP `-2.6486` edge `-0.0016` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
