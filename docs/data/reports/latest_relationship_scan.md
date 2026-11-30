# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T22:37:30.470828+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `38.4437` n `97` status `ready` deltaP `1.2918` edge `3.2017` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `3.0225` n `80` status `ready` deltaP `31.0764` edge `0.0447` maxDD `0.0`
- `market_context_high->equity_24h` score `1.9095` n `80` status `ready` deltaP `12.7778` edge `0.0936` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5607` n `80` status `ready` deltaP `10.1736` edge `0.0316` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3529` n `109` status `ready` deltaP `8.6771` edge `-0.0001` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0264` n `80` status `ready` deltaP `10.4861` edge `0.0153` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.5309` n `109` status `ready` deltaP `-1.3377` edge `-0.003` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6832` n `109` status `ready` deltaP `-4.8577` edge `-0.004` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7917` n `97` status `ready` deltaP `-4.1095` edge `0.0021` maxDD `-0.7634`
- `market_context_high->fx_4h` score `-0.8977` n `97` status `ready` deltaP `0.5077` edge `-0.0072` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.1156` n `109` status `ready` deltaP `-3.2646` edge `-0.0282` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.2973` n `109` status `ready` deltaP `-5.8328` edge `-0.0065` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-1.3586` n `97` status `ready` deltaP `-3.7968` edge `0.0548` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4658` n `80` status `ready` deltaP `1.6667` edge `-0.0943` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6756` n `97` status `ready` deltaP `-16.0957` edge `0.027` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9276` n `97` status `ready` deltaP `-11.6592` edge `0.0054` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0161` n `109` status `ready` deltaP `-8.228` edge `-0.0048` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.3151` n `97` status `ready` deltaP `5.3857` edge `0.1444` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.176` n `109` status `ready` deltaP `-11.3567` edge `-0.0751` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.5535` n `97` status `ready` deltaP `-10.3753` edge `-0.2281` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
