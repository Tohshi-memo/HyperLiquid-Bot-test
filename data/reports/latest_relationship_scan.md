# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T09:37:45.271325+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `778.8593` n `39` status `ready` deltaP `2.0638` edge `64.8984` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `68.5923` n `39` status `ready` deltaP `-2.8312` edge `5.7446` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.884` n `39` status `ready` deltaP `43.2425` edge `0.3641` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.7405` n `39` status `ready` deltaP `21.6425` edge `0.0349` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1197` n `39` status `ready` deltaP `18.4686` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8427` n `39` status `ready` deltaP `15.2518` edge `0.0395` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.461` n `39` status `ready` deltaP `11.3696` edge `0.009` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3817` n `39` status `ready` deltaP `-5.2319` edge `0.0087` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.7051` n `39` status `ready` deltaP `-7.7768` edge `0.0001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7417` n `39` status `ready` deltaP `-1.9001` edge `-0.0012` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-1.1733` n `39` status `ready` deltaP `9.9438` edge `-0.0396` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.8055` n `39` status `ready` deltaP `-6.1109` edge `-0.0375` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.9033` n `39` status `ready` deltaP `-15.3925` edge `0.0028` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.2065` n `39` status `ready` deltaP `-9.7229` edge `-0.0964` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.3164` n `39` status `ready` deltaP `-18.5497` edge `0.0664` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.7914` n `39` status `ready` deltaP `-15.1977` edge `-0.0227` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-2.9137` n `39` status `ready` deltaP `-11.0538` edge `-0.0682` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.1976` n `39` status `ready` deltaP `-16.8548` edge `-0.0616` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.8038` n `39` status `ready` deltaP `-21.8652` edge `-0.1071` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.1496` n `39` status `ready` deltaP `-39.2361` edge `0.2445` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
