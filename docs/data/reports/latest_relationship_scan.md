# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T14:52:30.197511+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `7027`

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

- `news_risk_high->unknown_4h` score `870.0391` n `42` status `ready` deltaP `7.7961` edge `72.4585` maxDD `-0.2439`
- `market_context_high->unknown_1h` score `274.1488` n `36` status `ready` deltaP `8.2668` edge `22.8098` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `213.3806` n `39` status `ready` deltaP `-1.6264` edge `17.8023` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `35.583` n `46` status `ready` deltaP `9.1122` edge `2.9216` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.0614` n `42` status `ready` deltaP `17.7701` edge `0.0046` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0505` n `36` status `ready` deltaP `12.6913` edge `0.0247` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `0.9437` n `39` status `ready` deltaP `24.0635` edge `-0.0132` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7423` n `46` status `ready` deltaP `12.7441` edge `0.0026` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.7315` n `42` status `ready` deltaP `12.8557` edge `0.0094` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `0.6059` n `36` status `ready` deltaP `16.2176` edge `-0.0038` maxDD `-0.7979`
- `news_risk_high->commodity_4h` score `0.1089` n `42` status `ready` deltaP `8.7616` edge `-0.0113` maxDD `-0.3182`
- `news_risk_high->fx_1h` score `-0.6157` n `46` status `ready` deltaP `-6.0726` edge `0.0002` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-1.3001` n `36` status `ready` deltaP `-8.4664` edge `-0.0586` maxDD `-1.7978`
- `market_context_high->fx_1h` score `-1.5373` n `36` status `ready` deltaP `-10.662` edge `-0.0103` maxDD `-0.4049`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`
- `news_risk_high->commodity_1h` score `-2.0149` n `46` status `ready` deltaP `-16.415` edge `-0.0057` maxDD `-0.222`
- `market_context_high->index_1h` score `-2.0772` n `36` status `ready` deltaP `-17.1823` edge `-0.0096` maxDD `-0.2493`
- `market_context_high->metal_1h` score `-2.1734` n `36` status `ready` deltaP `-16.9661` edge `-0.0114` maxDD `-0.5285`
- `news_risk_high->equity_1h` score `-2.7803` n `46` status `ready` deltaP `-12.2103` edge `-0.0782` maxDD `-1.7673`
- `news_risk_high->fx_24h` score `-2.8604` n `39` status `ready` deltaP `-15.2958` edge `-0.0278` maxDD `-1.3545`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
