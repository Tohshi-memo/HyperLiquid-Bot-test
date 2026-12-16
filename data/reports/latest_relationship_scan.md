# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T10:07:29.931874+00:00`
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

- `news_risk_high->unknown_4h` score `779.6765` n `39` status `ready` deltaP `2.0638` edge `64.9665` maxDD `-0.2437`
- `news_risk_high->unknown_24h` score `68.2491` n `39` status `ready` deltaP `-2.8312` edge `5.716` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.8597` n `39` status `ready` deltaP `42.8953` edge `0.3633` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.7768` n `39` status `ready` deltaP `21.9473` edge `0.0359` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1209` n `39` status `ready` deltaP `18.4686` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8537` n `39` status `ready` deltaP `15.4042` edge `0.0399` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4695` n `39` status `ready` deltaP `11.5193` edge `0.0091` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `-0.3902` n `39` status `ready` deltaP `-5.3816` edge `0.0086` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.7058` n `39` status `ready` deltaP `-7.7768` edge `0.0` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.7537` n `39` status `ready` deltaP `-2.0498` edge `-0.0012` maxDD `-0.1687`
- `news_risk_high->crypto_major_4h` score `-1.0623` n `39` status `ready` deltaP `10.2486` edge `-0.0274` maxDD `-10.1694`
- `news_risk_high->equity_1h` score `-1.7888` n `39` status `ready` deltaP `-5.9612` edge `-0.0371` maxDD `-1.7778`
- `news_risk_high->index_4h` score `-1.9021` n `39` status `ready` deltaP `-15.3925` edge `0.0029` maxDD `-0.3698`
- `news_risk_high->crypto_major_1h` score `-2.1605` n `39` status `ready` deltaP `-9.4235` edge `-0.0925` maxDD `-5.3997`
- `news_risk_high->index_24h` score `-2.2826` n `39` status `ready` deltaP `-18.2025` edge `0.0669` maxDD `-1.5283`
- `news_risk_high->fx_24h` score `-2.7974` n `39` status `ready` deltaP `-15.1977` edge `-0.0232` maxDD `-1.3545`
- `news_risk_high->equity_4h` score `-2.8595` n `39` status `ready` deltaP `-10.9014` edge `-0.0647` maxDD `-4.0731`
- `news_risk_high->crypto_alt_1h` score `-3.152` n `39` status `ready` deltaP `-16.5554` edge `-0.0598` maxDD `-3.7333`
- `news_risk_high->crypto_alt_4h` score `-4.699` n `39` status `ready` deltaP `-21.5604` edge `-0.1004` maxDD `-7.7958`
- `news_risk_high->crypto_alt_24h` score `-5.0786` n `39` status `ready` deltaP `-38.8889` edge `0.2481` maxDD `-19.9647`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
