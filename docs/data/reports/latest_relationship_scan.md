# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T06:52:40.197672+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9082`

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

- `news_risk_high->unknown_4h` score `838.7011` n `39` status `ready` deltaP `4.0455` edge `69.872` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `595.8046` n `39` status `ready` deltaP `-2.8312` edge `49.679` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `285.9202` n `33` status `ready` deltaP `8.7075` edge `23.7749` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.0234` n `33` status `ready` deltaP `4.609` edge `16.4904` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.6686` n `39` status `ready` deltaP `35.9509` edge `0.2569` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8154` n `33` status `ready` deltaP `27.5177` edge `0.0742` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4851` n `39` status `ready` deltaP `19.9656` edge `0.0248` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.263` n `39` status `ready` deltaP `19.8406` edge `0.0076` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.079` n `33` status `ready` deltaP `14.8559` edge `0.0796` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0394` n `33` status `ready` deltaP `18.3134` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6282` n `33` status `ready` deltaP `11.8071` edge `0.0312` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3262` n `39` status `ready` deltaP `9.2738` edge `0.0057` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2084` n `39` status `ready` deltaP `7.6298` edge `0.009` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1893` n `33` status `ready` deltaP `11.2159` edge `-0.0038` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1939` n `33` status `ready` deltaP `0.0182` edge `0.0228` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4293` n `33` status `ready` deltaP `-1.2158` edge `0.0061` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5484` n `39` status `ready` deltaP `-7.3277` edge `0.0013` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6031` n `39` status `ready` deltaP `-5.9804` edge `0.0012` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.621` n `33` status `ready` deltaP `-3.797` edge `0.0011` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8471` n `39` status `ready` deltaP `-3.0977` edge `-0.002` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
