# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T08:14:15.314150+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10540`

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

- `market_context_high->metal_24h` score `-0.0127` n `116` status `ready` deltaP `8.8601` edge `0.0471` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3831` n `145` status `ready` deltaP `4.4559` edge `0.0028` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6891` n `145` status `ready` deltaP `-1.4247` edge `-0.004` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.7004` n `145` status `ready` deltaP `-0.5854` edge `-0.0026` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-1.0191` n `143` status `ready` deltaP `0.2239` edge `0.0018` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1798` n `143` status `ready` deltaP `5.2277` edge `-0.0063` maxDD `-2.4829`
- `market_context_high->index_4h` score `-1.609` n `143` status `ready` deltaP `-4.618` edge `0.0044` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7228` n `145` status `ready` deltaP `-3.6486` edge `-0.0122` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.805` n `143` status `ready` deltaP `-2.2685` edge `-0.001` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8875` n `116` status `ready` deltaP `-10.7519` edge `-0.0182` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.7656` n `143` status `ready` deltaP `6.3289` edge `-0.0894` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.1189` n `143` status `ready` deltaP `4.8237` edge `-0.0806` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.439` n `145` status `ready` deltaP `-6.6374` edge `-0.0459` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.4752` n `116` status `ready` deltaP `0.1616` edge `-0.0806` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.5146` n `143` status `ready` deltaP `-7.4418` edge `0.0148` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.4165` n `116` status `ready` deltaP `-6.1362` edge `-0.0253` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6555` n `145` status `ready` deltaP `-5.1724` edge `-0.0867` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.7594` n `145` status `ready` deltaP `-6.8191` edge `-0.1116` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.4783` n `116` status `ready` deltaP `-11.2428` edge `-0.2244` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.9697` n `116` status `ready` deltaP `-23.5931` edge `-1.3484` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
