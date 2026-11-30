# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T08:07:25.844220+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9030`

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

- `market_context_high->equity_24h` score `3.6652` n `69` status `ready` deltaP `16.2893` edge `0.2165` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.7069` n `69` status `ready` deltaP `31.0764` edge `0.0184` maxDD `0.0`
- `market_context_high->index_24h` score `0.7468` n `69` status `ready` deltaP `13.6851` edge `0.0237` maxDD `-0.2158`
- `market_context_high->fx_24h` score `0.4332` n `69` status `ready` deltaP `12.0849` edge `0.0012` maxDD `-0.4313`
- `market_context_high->fx_1h` score `0.3095` n `92` status `ready` deltaP `9.5157` edge `0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4026` n `92` status `ready` deltaP `-1.9461` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6213` n `92` status `ready` deltaP `-1.8745` edge `-0.0089` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.676` n `92` status `ready` deltaP `-4.4194` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.9248` n `92` status `ready` deltaP `-4.9576` edge `-0.0119` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9263` n `92` status `ready` deltaP `-0.6893` edge `-0.0058` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9636` n `69` status `ready` deltaP `3.6459` edge `-0.0431` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5019` n `92` status `ready` deltaP `-15.065` edge `0.0424` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9232` n `92` status `ready` deltaP `-10.1802` edge `-0.0039` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9429` n `92` status `ready` deltaP `-4.0231` edge `-0.0186` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.1156` n `92` status `ready` deltaP `-4.3413` edge `-0.0543` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.368` n `92` status `ready` deltaP `-9.1448` edge `-0.0438` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0919` n `92` status `ready` deltaP `1.5774` edge `0.0702` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5963` n `92` status `ready` deltaP `-13.4991` edge `-0.12` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2206` n `92` status `ready` deltaP `-13.9051` edge `-0.2901` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.2027` n `69` status `ready` deltaP `-27.0456` edge `-0.4026` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
