# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T23:22:44.443671+00:00`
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

- `news_risk_high->unknown_4h` score `790.3532` n `39` status `ready` deltaP `4.1979` edge `65.842` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.5724` n `33` status `ready` deltaP `8.8599` edge `19.7449` maxDD `-0.1677`
- `news_risk_high->unknown_24h` score `233.701` n `39` status `ready` deltaP `-2.8312` edge `19.5037` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `196.2116` n `33` status `ready` deltaP `3.2617` edge `16.3484` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.35` n `39` status `ready` deltaP `40.6384` edge `0.313` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0169` n `33` status `ready` deltaP `28.1165` edge `0.087` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9394` n `39` status `ready` deltaP `23.3193` edge `0.0403` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3793` n `33` status `ready` deltaP `18.6669` edge `0.0927` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1754` n `39` status `ready` deltaP `18.9259` edge `0.0064` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0877` n `33` status `ready` deltaP `18.7625` edge `0.0368` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9235` n `33` status `ready` deltaP `15.1608` edge `0.0467` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5088` n `39` status `ready` deltaP `11.4408` edge `0.0221` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4384` n `39` status `ready` deltaP `10.6211` edge `0.0111` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1324` n `33` status `ready` deltaP `10.3012` edge `-0.005` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1131` n `33` status `ready` deltaP `1.2158` edge `0.0404` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3172` n `33` status `ready` deltaP `0.1315` edge `0.0115` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5001` n `39` status `ready` deltaP `-6.8786` edge `0.0045` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5969` n `33` status `ready` deltaP `-3.4976` edge `0.0022` maxDD `-0.0993`
- `news_risk_high->crypto_major_4h` score `-0.6229` n `39` status `ready` deltaP `11.4682` edge `0.0208` maxDD `-10.1694`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
