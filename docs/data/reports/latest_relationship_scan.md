# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T11:07:31.567204+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_1h` score `34.4715` n `37` status `ready` deltaP `-0.2063` edge `2.9016` maxDD `-1.2083`
- `news_risk_high->metal_1h` score `0.8665` n `37` status `ready` deltaP `14.1245` edge `-0.0006` maxDD `-0.0414`
- `news_risk_high->fx_1h` score `0.5525` n `37` status `ready` deltaP `9.9086` edge `0.0015` maxDD `-0.0549`
- `news_risk_high->crypto_alt_1h` score `0.5491` n `37` status `ready` deltaP `10.3658` edge `0.0517` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.3754` n `37` status `ready` deltaP `10.3739` edge `0.0418` maxDD `-2.3599`
- `market_context_high->metal_24h` score `0.2373` n `140` status `ready` deltaP `11.5153` edge `0.0508` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3918` n `140` status `ready` deltaP `3.6998` edge `0.0038` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4437` n `140` status `ready` deltaP `2.3952` edge `-0.0005` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.597` n `140` status `ready` deltaP `0.4491` edge `-0.0016` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5985` n `140` status `ready` deltaP `8.4887` edge `-0.0024` maxDD `-2.8067`
- `market_context_high->commodity_1h` score `-0.9924` n `140` status `ready` deltaP `-1.604` edge `-0.01` maxDD `-2.19`
- `market_context_high->index_24h` score `-1.0378` n `140` status `ready` deltaP `0.864` edge `0.0133` maxDD `-1.5022`
- `market_context_high->index_4h` score `-1.0454` n `140` status `ready` deltaP `-4.4295` edge `0.0032` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-1.0838` n `140` status `ready` deltaP `-1.3066` edge `0.0031` maxDD `-2.3332`
- `market_context_high->fx_4h` score `-1.6463` n `140` status `ready` deltaP `-0.1045` edge `-0.0022` maxDD `-1.0771`
- `news_risk_high->commodity_1h` score `-1.6916` n `37` status `ready` deltaP `-12.0287` edge `-0.0066` maxDD `-0.334`
- `news_risk_high->index_1h` score `-2.0402` n `37` status `ready` deltaP `-20.5778` edge `-0.0053` maxDD `-0.2026`
- `news_risk_high->equity_1h` score `-2.297` n `37` status `ready` deltaP `-14.4077` edge `-0.038` maxDD `-1.2556`
- `market_context_high->equity_4h` score `-2.5133` n `140` status `ready` deltaP `-8.1533` edge `-0.0106` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8299` n `140` status `ready` deltaP `-4.3884` edge `-0.0252` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
