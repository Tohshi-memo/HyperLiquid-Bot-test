# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T07:22:27.486937+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10596`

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

- `market_context_high->metal_24h` score `0.0472` n `116` status `ready` deltaP `9.381` edge `0.0513` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3816` n `145` status `ready` deltaP `4.4559` edge `0.003` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6883` n `145` status `ready` deltaP `-1.4247` edge `-0.0039` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.7016` n `145` status `ready` deltaP `-0.5854` edge `-0.0027` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-1.0465` n `141` status `ready` deltaP `-0.0033` edge `-0.0002` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1178` n `141` status `ready` deltaP `5.4845` edge `-0.0057` maxDD `-2.2545`
- `market_context_high->index_4h` score `-1.6721` n `141` status `ready` deltaP `-5.3321` edge `0.0039` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.7359` n `145` status `ready` deltaP `-3.7983` edge `-0.0123` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8824` n `141` status `ready` deltaP `-3.145` edge `-0.0016` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8906` n `116` status `ready` deltaP `-10.7519` edge `-0.0186` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.9174` n `141` status `ready` deltaP `5.7635` edge `-0.1051` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2572` n `141` status `ready` deltaP `4.1591` edge `-0.0939` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.3935` n `145` status `ready` deltaP `-6.1883` edge `-0.0451` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.5353` n `116` status `ready` deltaP `-0.1856` edge `-0.0833` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.6485` n `141` status `ready` deltaP `-8.2154` edge `0.0088` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.4153` n `116` status `ready` deltaP `-6.1362` edge `-0.0252` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.604` n `145` status `ready` deltaP `-4.873` edge `-0.0844` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.7342` n `145` status `ready` deltaP `-6.6694` edge `-0.1105` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.4541` n `116` status `ready` deltaP `-11.2428` edge `-0.2213` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.8128` n `116` status `ready` deltaP `-23.0723` edge `-1.3388` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
