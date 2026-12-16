# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T09:22:31.142845+00:00`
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

- `news_risk_high->unknown_4h` score `778.4669` n `39` status `ready` deltaP `2.0638` edge `64.8657` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `69.2775` n `39` status `ready` deltaP `-2.8312` edge `5.8017` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.8985` n `39` status `ready` deltaP `43.4162` edge `0.3648` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.7211` n `39` status `ready` deltaP `21.49` edge `0.0343` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1197` n `39` status `ready` deltaP `18.4686` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8434` n `39` status `ready` deltaP `15.2518` edge `0.0396` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4594` n `39` status `ready` deltaP `11.3696` edge `0.0088` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3825` n `39` status `ready` deltaP `-5.2319` edge `0.0086` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.7043` n `39` status `ready` deltaP `-7.7768` edge `0.0002` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7285` n `39` status `ready` deltaP `-1.7504` edge `-0.0011` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-1.2288` n `39` status `ready` deltaP `9.7913` edge `-0.0457` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.8043` n `39` status `ready` deltaP `-6.1109` edge `-0.0374` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.9057` n `39` status `ready` deltaP `-15.3925` edge `0.0026` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.2345` n `39` status `ready` deltaP `-9.8726` edge `-0.099` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.3327` n `39` status `ready` deltaP `-18.7233` edge `0.0662` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.7739` n `39` status `ready` deltaP `-15.0241` edge `-0.0224` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-2.9463` n `39` status `ready` deltaP `-11.2063` edge `-0.0699` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.2264` n `39` status `ready` deltaP `-17.0045` edge `-0.063` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.8556` n `39` status `ready` deltaP `-22.0177` edge `-0.1104` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.1688` n `39` status `ready` deltaP `-39.2361` edge `0.2429` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
