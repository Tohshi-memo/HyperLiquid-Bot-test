# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T05:07:29.013396+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9158`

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

- `news_risk_high->unknown_4h` score `812.2085` n `39` status `ready` deltaP `3.8931` edge `67.6653` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `510.2938` n `39` status `ready` deltaP `-2.8312` edge `42.5531` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `259.4277` n `33` status `ready` deltaP `8.5551` edge `21.5682` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.2926` n `33` status `ready` deltaP `4.1599` edge `16.4325` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.8605` n `39` status `ready` deltaP `37.1662` edge `0.2734` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7723` n `33` status `ready` deltaP `27.0686` edge `0.0736` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.6257` n `39` status `ready` deltaP `21.0327` edge `0.0294` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2594` n `39` status `ready` deltaP `19.8406` edge `0.0073` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1397` n `33` status `ready` deltaP `15.6181` edge `0.0823` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0332` n `33` status `ready` deltaP `18.1637` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.7196` n `33` status `ready` deltaP `12.8742` edge `0.0358` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3683` n `39` status `ready` deltaP `9.8726` edge `0.0071` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2691` n `39` status `ready` deltaP `8.392` edge `0.0117` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1869` n `33` status `ready` deltaP `11.2159` edge `-0.0041` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1412` n `33` status `ready` deltaP `0.4673` edge `0.0242` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3873` n `33` status `ready` deltaP `-0.617` edge `0.0075` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5546` n `39` status `ready` deltaP `-7.4774` edge `0.0015` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6039` n `33` status `ready` deltaP `-3.4976` edge `0.0013` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6116` n `39` status `ready` deltaP `-6.1301` edge `0.0011` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8208` n `39` status `ready` deltaP `-2.7983` edge `-0.0018` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
