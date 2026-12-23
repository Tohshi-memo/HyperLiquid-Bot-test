# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T11:07:47.998196+00:00`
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

- `market_context_high->metal_24h` score `-0.1658` n `107` status `ready` deltaP `7.9731` edge `0.0325` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.3578` n `121` status `ready` deltaP `2.3593` edge `-0.0019` maxDD `-0.4916`
- `market_context_high->commodity_1h` score `-0.6774` n `121` status `ready` deltaP `-3.797` edge `-0.006` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7722` n `121` status `ready` deltaP `3.6068` edge `-0.0113` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.8753` n `121` status `ready` deltaP `2.6519` edge `0.0004` maxDD `-0.7573`
- `market_context_high->metal_1h` score `-1.3385` n `121` status `ready` deltaP `-3.2575` edge `-0.0082` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.638` n `121` status `ready` deltaP `-13.2748` edge `-0.0138` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8701` n `121` status `ready` deltaP `-11.0791` edge `-0.0114` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.5065` n `107` status `ready` deltaP `-2.4467` edge `-0.0927` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.5734` n `121` status `ready` deltaP `-6.2223` edge `-0.0305` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.5867` n `107` status `ready` deltaP `-15.1026` edge `-0.0461` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.0009` n `107` status `ready` deltaP `-2.7875` edge `-0.0168` maxDD `-5.1751`
- `market_context_high->equity_4h` score `-4.1359` n `121` status `ready` deltaP `-16.8615` edge `-0.1562` maxDD `-12.931`
- `market_context_high->equity_1h` score `-5.0716` n `121` status `ready` deltaP `-17.6003` edge `-0.1099` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.5122` n `121` status `ready` deltaP `-11.0791` edge `-0.1379` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.6735` n `121` status `ready` deltaP `-12.2049` edge `-0.1658` maxDD `-15.7166`
- `market_context_high->crypto_major_4h` score `-7.6475` n `121` status `ready` deltaP `-3.4217` edge `-0.2839` maxDD `-19.7795`
- `market_context_high->crypto_alt_4h` score `-7.9513` n `121` status `ready` deltaP `-7.1129` edge `-0.2638` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-13.8862` n `107` status `ready` deltaP `-16.7575` edge `-0.5107` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-39.4078` n `107` status `ready` deltaP `-27.5296` edge `-1.692` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
