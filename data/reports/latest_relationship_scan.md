# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T22:37:27.679342+00:00`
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

- `market_context_high->metal_24h` score `-0.1873` n `108` status `ready` deltaP `5.7871` edge `0.0452` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3171` n `140` status `ready` deltaP `2.6604` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4812` n `140` status `ready` deltaP `2.87` edge `0.0008` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7261` n `128` status `ready` deltaP `6.0403` edge `-0.0126` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.7646` n `140` status `ready` deltaP `-2.7417` edge `-0.0049` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.1619` n `128` status `ready` deltaP `-1.3529` edge `-0.006` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.3672` n `128` status `ready` deltaP `2.3247` edge `0.0019` maxDD `-0.8401`
- `market_context_high->commodity_1h` score `-1.9418` n `140` status `ready` deltaP `-5.8768` edge `-0.0156` maxDD `-2.2299`
- `market_context_high->index_4h` score `-2.0139` n `128` status `ready` deltaP `-8.8987` edge `-0.0008` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.196` n `108` status `ready` deltaP `-14.5834` edge `-0.0322` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.5938` n `108` status `ready` deltaP `0.3473` edge `-0.082` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.42` n `128` status `ready` deltaP `3.8682` edge `-0.1569` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6751` n `140` status `ready` deltaP `-8.0282` edge `-0.0563` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0124` n `108` status `ready` deltaP `-3.125` edge `-0.0191` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.5808` n `128` status `ready` deltaP `-12.519` edge `-0.0402` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-5.0646` n `140` status `ready` deltaP `-7.6604` edge `-0.1042` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.2122` n `140` status `ready` deltaP `-9.3884` edge `-0.1322` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.3246` n `128` status `ready` deltaP `-0.3049` edge `-0.1736` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.6231` n `108` status `ready` deltaP `-15.3935` edge `-0.3435` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.3626` n `108` status `ready` deltaP `-25.4051` edge `-1.4524` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
