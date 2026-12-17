# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T12:52:22.754042+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `market_context_high->unknown_24h` score `935.3094` n `33` status `ready` deltaP `3.4722` edge `77.9193` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8602` n `39` status `ready` deltaP `4.6553` edge `71.1312` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.8275` n `39` status `ready` deltaP `-4.2201` edge `52.7735` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.0794` n `33` status `ready` deltaP `9.3173` edge `25.0341` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8728` n `33` status `ready` deltaP `5.8066` edge `18.0532` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.9094` n `33` status `ready` deltaP `27.5884` edge `1.2912` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.8454` n `33` status `ready` deltaP `25.6787` edge `1.1442` maxDD `-4.5951`
- `market_context_high->equity_24h` score `9.0638` n `33` status `ready` deltaP `23.911` edge `0.6811` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.3517` n `33` status `ready` deltaP `28.1724` edge `0.2166` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.211` n `33` status `ready` deltaP `39.7096` edge `0.3102` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.3888` n `33` status `ready` deltaP `32.1654` edge `0.0925` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.984` n `39` status `ready` deltaP `31.7842` edge `0.1969` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.62` n `33` status `ready` deltaP `26.4698` edge `0.0649` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.3907` n `39` status `ready` deltaP `19.3559` edge `0.021` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2811` n `33` status `ready` deltaP `16.8376` edge `0.0923` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1766` n `39` status `ready` deltaP `18.9259` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0799` n `33` status `ready` deltaP `18.7625` edge `0.0358` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5669` n `33` status `ready` deltaP `11.1974` edge `0.0274` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4105` n `39` status `ready` deltaP `9.6115` edge `0.0217` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.327` n `39` status `ready` deltaP `9.2738` edge `0.0058` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
