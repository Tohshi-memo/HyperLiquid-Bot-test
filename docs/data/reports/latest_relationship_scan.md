# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T22:52:31.674251+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10128`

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

- `market_context_high->metal_24h` score `-0.1818` n `108` status `ready` deltaP `5.7871` edge `0.0459` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3339` n `141` status `ready` deltaP `2.4504` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.5041` n `141` status `ready` deltaP `2.4748` edge `0.0005` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.6998` n `129` status `ready` deltaP `6.3977` edge `-0.0116` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.7454` n `141` status `ready` deltaP `-2.3718` edge `-0.0049` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.1327` n `129` status `ready` deltaP `-0.9713` edge `-0.0048` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.3506` n `129` status `ready` deltaP `2.5478` edge `0.0018` maxDD `-0.8401`
- `market_context_high->commodity_1h` score `-1.905` n `141` status `ready` deltaP `-5.4614` edge `-0.0153` maxDD `-2.2299`
- `market_context_high->index_4h` score `-1.9742` n `129` status `ready` deltaP `-8.4929` edge `-0.0002` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.1928` n `108` status `ready` deltaP `-14.5834` edge `-0.0318` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.5619` n `108` status `ready` deltaP `0.5209` edge `-0.0805` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.424` n `129` status `ready` deltaP `3.5663` edge `-0.1554` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.689` n `141` status `ready` deltaP `-8.2027` edge `-0.0563` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0136` n `108` status `ready` deltaP `-3.125` edge `-0.0192` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.4891` n `129` status `ready` deltaP `-12.0769` edge `-0.0355` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.0053` n `141` status `ready` deltaP `-7.2652` edge `-0.1019` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.1605` n `141` status `ready` deltaP `-8.9831` edge `-0.1306` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.3146` n `129` status `ready` deltaP `-0.54` edge `-0.1712` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.5911` n `108` status `ready` deltaP `-15.3935` edge `-0.3394` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.176` n `108` status `ready` deltaP `-25.2315` edge `-1.438` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
