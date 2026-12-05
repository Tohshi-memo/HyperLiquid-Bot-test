# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T06:52:26.071280+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6626`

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

- `market_context_high->unknown_4h` score `605.0959` n `87` status `ready` deltaP `2.5091` edge `50.4146` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `32.0875` n `87` status `ready` deltaP `33.5908` edge `2.8972` maxDD `-27.441`
- `market_context_high->equity_24h` score `14.1461` n `87` status `ready` deltaP `23.3537` edge `1.0428` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `9.1458` n `87` status `ready` deltaP `32.31` edge `1.1258` maxDD `-8.8264`
- `market_context_high->crypto_alt_24h` score `8.5507` n `87` status `ready` deltaP `28.2986` edge `1.8634` maxDD `-66.7982`
- `market_context_high->commodity_24h` score `6.7909` n `87` status `ready` deltaP `41.5888` edge `0.381` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.889` n `87` status `ready` deltaP `27.7778` edge `0.1389` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.3798` n `87` status `ready` deltaP `15.9378` edge `0.7385` maxDD `-22.5821`
- `market_context_high->fx_1h` score `0.6763` n `87` status `ready` deltaP `12.4647` edge `0.0016` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.6435` n `87` status `ready` deltaP `6.2633` edge `0.1893` maxDD `-9.2181`
- `market_context_high->equity_4h` score `0.622` n `87` status `ready` deltaP `7.508` edge `0.1888` maxDD `-4.0619`
- `market_context_high->commodity_4h` score `-0.003` n `87` status `ready` deltaP `2.8946` edge `0.0567` maxDD `-1.0997`
- `market_context_high->fx_4h` score `-0.1053` n `87` status `ready` deltaP `9.5931` edge `-0.0022` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.2066` n `87` status `ready` deltaP `4.269` edge `0.0012` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.2193` n `87` status `ready` deltaP `-1.3336` edge `0.1379` maxDD `-8.9037`
- `market_context_high->fx_24h` score `-0.4141` n `87` status `ready` deltaP `16.2596` edge `0.0368` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.4231` n `87` status `ready` deltaP `-1.5693` edge `0.0015` maxDD `-0.2889`
- `market_context_high->index_4h` score `-0.4421` n `87` status `ready` deltaP `-2.2148` edge `0.0289` maxDD `-0.3317`
- `market_context_high->equity_1h` score `-0.8835` n `87` status `ready` deltaP `-3.6651` edge `-0.0038` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.698` n `87` status `ready` deltaP `-9.4174` edge `-0.0162` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
