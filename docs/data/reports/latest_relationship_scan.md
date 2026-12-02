# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T10:37:27.477478+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8792`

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

- `market_context_high->unknown_4h` score `221.1552` n `116` status `ready` deltaP `0.7149` edge `18.4315` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.7338` n `116` status `ready` deltaP `29.7594` edge `0.2051` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1851` n `116` status `ready` deltaP `7.4642` edge `-0.0025` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2945` n `116` status `ready` deltaP `16.7924` edge `0.03` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6525` n `116` status `ready` deltaP `-4.0419` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7479` n `116` status `ready` deltaP `-4.491` edge `-0.0098` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9546` n `116` status `ready` deltaP `-6.5197` edge `-0.0162` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1108` n `116` status `ready` deltaP `-2.1851` edge `-0.0253` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.2985` n `116` status `ready` deltaP `7.6114` edge `0.2599` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3052` n `116` status `ready` deltaP `-2.8753` edge `-0.0551` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6442` n `116` status `ready` deltaP `-4.6459` edge `0.019` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.732` n `116` status `ready` deltaP `-14.0507` edge `0.0062` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1199` n `116` status `ready` deltaP `-13.2569` edge `-0.0086` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.5958` n `116` status `ready` deltaP `-3.874` edge `-0.1033` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7886` n `116` status `ready` deltaP `-8.5846` edge `-0.0448` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8287` n `116` status `ready` deltaP `-13.8036` edge `-0.0505` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-4.5555` n `116` status `ready` deltaP `1.4608` edge `-0.3697` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.9597` n `116` status `ready` deltaP `-1.8139` edge `-0.218` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0326` n `116` status `ready` deltaP `-6.1396` edge `-0.0641` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
