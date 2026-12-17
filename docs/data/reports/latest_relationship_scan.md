# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T00:22:28.314861+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.6712` n `39` status `ready` deltaP `4.1979` edge `65.8685` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `282.0442` n `39` status `ready` deltaP `-2.8312` edge `23.5323` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.8904` n `33` status `ready` deltaP `8.8599` edge `19.7714` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.28` n `33` status `ready` deltaP `3.2617` edge `16.3541` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.2632` n `39` status `ready` deltaP `39.9439` edge `0.3065` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9534` n `33` status `ready` deltaP `27.8171` edge `0.0837` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.8462` n `39` status `ready` deltaP `22.7095` edge `0.0366` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3336` n `33` status `ready` deltaP `18.0571` edge `0.0909` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.151` n `39` status `ready` deltaP `18.621` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0776` n `33` status `ready` deltaP `18.6128` edge `0.0365` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8629` n `33` status `ready` deltaP `14.551` edge `0.043` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.463` n `39` status `ready` deltaP `10.831` edge `0.0203` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.415` n `39` status `ready` deltaP `10.3217` edge `0.0101` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1165` n `33` status `ready` deltaP `9.9963` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0783` n `33` status `ready` deltaP `1.0661` edge `0.0385` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3405` n `33` status `ready` deltaP `-0.1679` edge `0.0105` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5102` n `39` status `ready` deltaP `-7.0283` edge `0.0042` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5977` n `33` status `ready` deltaP `-3.4976` edge `0.0021` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.7514` n `39` status `ready` deltaP `10.8584` edge `0.0084` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
