# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T10:52:34.416547+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->metal_24h` score `-0.0713` n `108` status `ready` deltaP `8.4491` edge `0.0372` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4041` n `122` status `ready` deltaP `1.9461` edge `-0.0023` maxDD `-0.5482`
- `market_context_high->commodity_1h` score `-0.658` n `122` status `ready` deltaP `-3.4996` edge `-0.0055` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7412` n `122` status `ready` deltaP `3.8135` edge `-0.0087` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3626` n `122` status `ready` deltaP `-3.5143` edge `-0.0085` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3891` n `122` status `ready` deltaP `2.2116` edge `-0.0002` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.6105` n `122` status `ready` deltaP `-12.8074` edge `-0.0134` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8841` n `122` status `ready` deltaP `-11.2545` edge `-0.0114` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.4229` n `108` status `ready` deltaP `-2.257` edge `-0.087` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.5862` n `122` status `ready` deltaP `-6.4424` edge `-0.0301` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.5104` n `108` status `ready` deltaP `-14.5834` edge `-0.0432` maxDD `-1.5022`
- `market_context_high->crypto_alt_1h` score `-3.5463` n `122` status `ready` deltaP `-10.7343` edge `-0.1355` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-4.0682` n `122` status `ready` deltaP `-16.3534` edge `-0.1509` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0725` n `108` status `ready` deltaP `-3.125` edge `-0.018` maxDD `-5.3766`
- `market_context_high->equity_1h` score `-5.0876` n `122` status `ready` deltaP `-17.7555` edge `-0.1102` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6238` n `122` status `ready` deltaP `-11.8533` edge `-0.164` maxDD `-15.7166`
- `market_context_high->crypto_major_4h` score `-7.7449` n `122` status `ready` deltaP `-3.6961` edge `-0.2854` maxDD `-20.1628`
- `market_context_high->crypto_alt_4h` score `-7.8808` n `122` status `ready` deltaP `-6.6523` edge `-0.261` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-13.5042` n `108` status `ready` deltaP `-16.3774` edge `-0.4814` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-39.0022` n `108` status `ready` deltaP `-26.794` edge `-1.6631` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
