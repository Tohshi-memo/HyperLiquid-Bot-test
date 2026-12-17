# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T03:37:27.977150+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9004`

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

- `news_risk_high->unknown_4h` score `790.1371` n `39` status `ready` deltaP `4.0455` edge `65.825` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `437.605` n `39` status `ready` deltaP `-2.8312` edge `36.4957` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.3562` n `33` status `ready` deltaP `8.7075` edge `19.7279` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.6771` n `33` status `ready` deltaP `3.8605` edge `16.3832` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.0099` n `39` status `ready` deltaP `38.2078` edge `0.2856` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7927` n `33` status `ready` deltaP `27.2183` edge `0.0743` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7468` n `39` status `ready` deltaP `21.9473` edge `0.0334` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.274` n `39` status `ready` deltaP `19.993` edge `0.0075` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.2215` n `33` status `ready` deltaP `16.5327` edge `0.0867` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0082` n `33` status `ready` deltaP `17.7146` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.7983` n `33` status `ready` deltaP `13.7888` edge `0.0398` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3691` n `39` status `ready` deltaP `9.8726` edge `0.0072` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.351` n `39` status `ready` deltaP `9.3066` edge `0.0161` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1964` n `33` status `ready` deltaP `11.3683` edge `-0.0039` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0909` n `33` status `ready` deltaP `0.7667` edge `0.0264` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3865` n `33` status `ready` deltaP `-0.617` edge `0.0076` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5795` n `39` status `ready` deltaP `-7.9265` edge `0.0013` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6031` n `33` status `ready` deltaP `-3.4976` edge `0.0014` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6124` n `39` status `ready` deltaP `-6.1301` edge `0.001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8196` n `39` status `ready` deltaP `-2.7983` edge `-0.0017` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
