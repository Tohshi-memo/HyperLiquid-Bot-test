# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T08:22:25.300722+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8702`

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

- `market_context_high->equity_24h` score `4.0175` n `70` status `ready` deltaP `16.5377` edge `0.2442` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.6786` n `70` status `ready` deltaP `30.9028` edge `0.0172` maxDD `0.0`
- `market_context_high->index_24h` score `0.8159` n `70` status `ready` deltaP `13.9335` edge `0.0278` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.3272` n `70` status `ready` deltaP `11.2153` edge `-0.0008` maxDD `-0.5621`
- `market_context_high->fx_1h` score `0.3103` n `92` status `ready` deltaP `9.5157` edge `0.0004` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4026` n `92` status `ready` deltaP `-1.9461` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6104` n `92` status `ready` deltaP `-1.7248` edge `-0.0085` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6674` n `92` status `ready` deltaP `-4.2697` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9138` n `92` status `ready` deltaP `-4.8051` edge `-0.0115` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9275` n `92` status `ready` deltaP `-0.6893` edge `-0.0059` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9502` n `70` status `ready` deltaP `3.9485` edge `-0.0434` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5058` n `92` status `ready` deltaP `-15.065` edge `0.0419` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.924` n `92` status `ready` deltaP `-10.1802` edge `-0.004` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9429` n `92` status `ready` deltaP `-4.0231` edge `-0.0186` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.0893` n `92` status `ready` deltaP `-4.1916` edge `-0.0531` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3524` n `92` status `ready` deltaP `-8.9951` edge `-0.0428` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.077` n `92` status `ready` deltaP `1.7298` edge `0.0711` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5915` n `92` status `ready` deltaP `-13.4991` edge `-0.1196` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2206` n `92` status `ready` deltaP `-13.9051` edge `-0.2901` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-12.1168` n `70` status `ready` deltaP `-26.1012` edge `-0.3621` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
