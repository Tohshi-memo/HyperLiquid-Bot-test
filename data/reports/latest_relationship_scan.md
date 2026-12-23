# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T17:37:33.582102+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10102`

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

- `market_context_high->metal_24h` score `-0.3433` n `108` status `ready` deltaP `5.7871` edge `0.0252` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.403` n `120` status `ready` deltaP `1.5619` edge `-0.0017` maxDD `-0.3838`
- `market_context_high->commodity_4h` score `-0.7409` n `117` status `ready` deltaP `4.7608` edge `-0.0131` maxDD `-1.4231`
- `market_context_high->fx_4h` score `-0.8147` n `117` status `ready` deltaP `3.6938` edge `0.0017` maxDD `-0.7948`
- `market_context_high->commodity_1h` score `-1.0417` n `120` status `ready` deltaP `-6.8363` edge `-0.0167` maxDD `-1.7025`
- `market_context_high->metal_1h` score `-1.2659` n `120` status `ready` deltaP `-2.5449` edge `-0.0069` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.5866` n `117` status `ready` deltaP `-12.7528` edge `-0.0107` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.91` n `120` status `ready` deltaP `-10.983` edge `-0.0111` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.2974` n `108` status `ready` deltaP `-14.5834` edge `-0.0452` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3978` n `117` status `ready` deltaP `-5.9803` edge `-0.026` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.3444` n `108` status `ready` deltaP `-3.125` edge `-0.1214` maxDD `-5.2506`
- `market_context_high->fx_24h` score `-3.9908` n `108` status `ready` deltaP `-3.125` edge `-0.0173` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.0301` n `117` status `ready` deltaP `-17.881` edge `-0.1394` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.1263` n `117` status `ready` deltaP `-0.0247` edge `-0.2215` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0589` n `120` status `ready` deltaP `-16.7764` edge `-0.1133` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.9522` n `120` status `ready` deltaP `-11.9461` edge `-0.1496` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.1657` n `120` status `ready` deltaP `-13.7625` edge `-0.1825` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.4999` n `117` status `ready` deltaP `-5.0058` edge `-0.2402` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.6784` n `108` status `ready` deltaP `-15.3935` edge `-0.4788` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.7358` n `108` status `ready` deltaP `-26.794` edge `-1.6409` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
