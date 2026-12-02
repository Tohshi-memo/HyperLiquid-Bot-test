# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T13:22:43.141787+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8200`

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

- `market_context_high->unknown_4h` score `256.2576` n `116` status `ready` deltaP `0.7149` edge `21.3567` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5802` n `116` status `ready` deltaP `29.7594` edge `0.1923` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.265` n `116` status `ready` deltaP `9.1834` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.189` n `116` status `ready` deltaP `7.4642` edge `-0.003` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2769` n `116` status `ready` deltaP `16.966` edge `0.0311` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.7027` n `116` status `ready` deltaP `-3.8922` edge `-0.008` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.707` n `116` status `ready` deltaP `-4.9401` edge `-0.0065` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8759` n `116` status `ready` deltaP `-0.449` edge `-0.0173` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0278` n `116` status `ready` deltaP `-7.5676` edge `-0.0186` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.2997` n `116` status `ready` deltaP `8.0687` edge `0.2567` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.4275` n `116` status `ready` deltaP `-3.7735` edge `-0.0648` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.6968` n `116` status `ready` deltaP `-13.8983` edge `0.0097` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7323` n `116` status `ready` deltaP `-5.2447` edge `0.0117` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.2011` n `116` status `ready` deltaP `-14.324` edge `-0.0119` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.915` n `116` status `ready` deltaP `-4.9411` edge `-0.1371` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9312` n `116` status `ready` deltaP `-9.7822` edge `-0.0551` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1068` n `116` status `ready` deltaP `-15.4805` edge `-0.0625` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.2699` n `116` status `ready` deltaP `3.3705` edge `-0.2753` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.6264` n `116` status `ready` deltaP `-0.0778` edge `-0.2018` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.2169` n `116` status `ready` deltaP `-7.3591` edge `-0.0796` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
