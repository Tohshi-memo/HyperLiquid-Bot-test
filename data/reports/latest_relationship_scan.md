# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T17:07:37.295114+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_24h` score `-0.2206` n `117` status `ready` deltaP `7.6656` edge `0.0383` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2579` n `140` status `ready` deltaP `5.9453` edge `0.006` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5316` n `140` status `ready` deltaP `0.7485` edge `-0.0008` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6532` n `140` status `ready` deltaP `7.4216` edge `-0.0023` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.664` n `140` status `ready` deltaP `-0.2994` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.6999` n `140` status `ready` deltaP `4.486` edge `0.0137` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0531` n `140` status `ready` deltaP `-2.8016` edge `-0.0098` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1152` n `140` status `ready` deltaP `-5.8014` edge `0.0034` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.8349` n `117` status `ready` deltaP `-10.3099` edge `-0.0144` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9142` n `140` status `ready` deltaP `-3.1533` edge `-0.0042` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.3911` n `140` status `ready` deltaP `-8.4582` edge `0.0071` maxDD `-12.5811`
- `market_context_high->commodity_24h` score `-2.5871` n `117` status `ready` deltaP `1.2821` edge `-0.0771` maxDD `-14.3835`
- `market_context_high->equity_1h` score `-2.8226` n `140` status `ready` deltaP `-4.6878` edge `-0.0226` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8274` n `140` status `ready` deltaP `6.0845` edge `-0.0957` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.3092` n `140` status `ready` deltaP `3.8197` edge `-0.0983` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.3779` n `117` status `ready` deltaP `-5.7426` edge `-0.0247` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7788` n `140` status `ready` deltaP `-6.4286` edge `-0.0886` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.4362` n `140` status `ready` deltaP `-5.2181` edge `-0.1033` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.352` n `117` status `ready` deltaP `-10.7639` edge `-0.2129` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-34.1679` n `117` status `ready` deltaP `-24.9065` edge `-1.3248` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
