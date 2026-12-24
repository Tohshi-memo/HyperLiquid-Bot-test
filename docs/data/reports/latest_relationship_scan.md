# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T03:07:33.314811+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10863`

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

- `market_context_high->metal_24h` score `0.213` n `116` status `ready` deltaP `9.5546` edge `0.0714` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4118` n `141` status `ready` deltaP `1.5522` edge `-0.0019` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4488` n `141` status `ready` deltaP `3.373` edge `0.0016` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.7018` n `141` status `ready` deltaP `-1.6233` edge `-0.0043` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.02` n `141` status `ready` deltaP `-0.0033` edge `0.0032` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.1396` n `141` status `ready` deltaP `5.3321` edge `-0.0065` maxDD `-2.2545`
- `market_context_high->fx_4h` score `-1.7716` n `141` status `ready` deltaP `-1.9254` edge `-0.0005` maxDD `-1.0771`
- `market_context_high->index_4h` score `-1.7827` n `141` status `ready` deltaP `-6.3992` edge `0.0018` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.8139` n `141` status `ready` deltaP `-4.5632` edge `-0.0137` maxDD `-2.2299`
- `market_context_high->index_24h` score `-1.9055` n `116` status `ready` deltaP `-10.7519` edge `-0.0205` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.9222` n `141` status `ready` deltaP `5.6111` edge `-0.1047` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.4253` n `141` status `ready` deltaP `2.7872` edge `-0.1063` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.5344` n `141` status `ready` deltaP `-7.3045` edge `-0.0494` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.7736` n `116` status `ready` deltaP `-0.3592` edge `-0.102` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.9211` n `141` status `ready` deltaP `-9.2825` edge `-0.0068` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3545` n `116` status `ready` deltaP `-5.6154` edge `-0.0236` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7847` n `141` status `ready` deltaP `-6.0676` edge `-0.0915` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.9746` n `141` status `ready` deltaP `-8.3843` edge `-0.1191` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.3472` n `116` status `ready` deltaP `-11.2428` edge `-0.2076` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.3068` n `116` status `ready` deltaP `-22.5515` edge `-1.3001` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
