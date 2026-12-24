# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T07:52:50.352917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10564`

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

- `market_context_high->metal_24h` score `0.0073` n `116` status `ready` deltaP `9.0337` edge `0.0485` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3738` n `145` status `ready` deltaP `4.6056` edge `0.003` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6969` n `145` status `ready` deltaP `-1.5744` edge `-0.004` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.7004` n `145` status `ready` deltaP `-0.5854` edge `-0.0026` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-1.0374` n `142` status `ready` deltaP `0.0365` edge `0.0007` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1382` n `142` status `ready` deltaP `5.4298` edge `-0.0058` maxDD `-2.3532`
- `market_context_high->index_4h` score `-1.6398` n `142` status `ready` deltaP `-4.9725` edge `0.0042` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.724` n `145` status `ready` deltaP `-3.6486` edge `-0.0123` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8374` n `142` status `ready` deltaP `-2.628` edge `-0.0013` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8891` n `116` status `ready` deltaP `-10.7519` edge `-0.0184` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.8527` n `142` status `ready` deltaP `6.0482` edge `-0.0987` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.1992` n `142` status `ready` deltaP `4.4937` edge `-0.0887` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.4258` n `145` status `ready` deltaP `-6.4877` edge `-0.0458` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.4848` n `116` status `ready` deltaP `0.1616` edge `-0.0814` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.5742` n `142` status `ready` deltaP `-7.8259` edge `0.0124` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.4015` n `116` status `ready` deltaP `-5.9626` edge `-0.0252` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6291` n `145` status `ready` deltaP `-5.0227` edge `-0.0855` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.7342` n `145` status `ready` deltaP `-6.6694` edge `-0.1105` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.472` n `116` status `ready` deltaP `-11.2428` edge `-0.2236` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.9162` n `116` status `ready` deltaP `-23.4195` edge `-1.3451` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
