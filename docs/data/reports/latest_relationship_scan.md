# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T11:07:32.229737+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10547`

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

- `market_context_high->metal_24h` score `-0.2324` n `116` status `ready` deltaP `7.124` edge `0.0305` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3722` n `145` status `ready` deltaP `4.6056` edge `0.0032` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6361` n `145` status `ready` deltaP `-0.5265` edge `-0.0032` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.6848` n `145` status `ready` deltaP `-0.4357` edge `-0.0023` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-0.9429` n `145` status `ready` deltaP `1.1943` edge `0.0051` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1586` n `145` status `ready` deltaP `5.9052` edge `-0.005` maxDD `-2.8067`
- `market_context_high->index_4h` score `-1.5344` n `145` status `ready` deltaP `-3.8509` edge `0.0055` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.694` n `145` status `ready` deltaP `-3.3492` edge `-0.0118` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8123` n `145` status `ready` deltaP `-2.254` edge `-0.0017` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8696` n `116` status `ready` deltaP `-10.7519` edge `-0.0159` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.588` n `145` status `ready` deltaP `6.8787` edge `-0.0703` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.0096` n `145` status `ready` deltaP `5.4699` edge `-0.0709` maxDD `-22.1134`
- `market_context_high->equity_4h` score `-3.3467` n `145` status `ready` deltaP `-6.9943` edge `0.025` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-3.3856` n `145` status `ready` deltaP `-6.6374` edge `-0.042` maxDD `-10.3376`
- `market_context_high->commodity_24h` score `-3.414` n `116` status `ready` deltaP `0.1616` edge `-0.0755` maxDD `-11.1392`
- `market_context_high->fx_24h` score `-4.3979` n `116` status `ready` deltaP `-5.9626` edge `-0.0249` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6376` n `145` status `ready` deltaP `-4.873` edge `-0.0872` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.7474` n `145` status `ready` deltaP `-6.8191` edge `-0.1106` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.575` n `116` status `ready` deltaP `-11.2428` edge `-0.2383` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.8132` n `116` status `ready` deltaP `-25.6765` edge `-1.4048` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
