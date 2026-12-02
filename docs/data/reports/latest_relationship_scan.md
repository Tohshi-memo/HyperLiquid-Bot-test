# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T00:22:38.845719+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7804`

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

- `market_context_high->unknown_4h` score `180.896` n `116` status `ready` deltaP `0.41` edge `15.0786` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9844` n `114` status `ready` deltaP `29.5779` edge `0.2272` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3647` n `116` status `ready` deltaP `10.9798` edge `0.0019` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1624` n `116` status `ready` deltaP `7.6167` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2748` n `114` status `ready` deltaP `17.4251` edge `0.0283` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5703` n `116` status `ready` deltaP `-1.6467` edge `-0.006` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6703` n `116` status `ready` deltaP `-4.491` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8751` n `116` status `ready` deltaP `-5.4718` edge `-0.013` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9716` n `116` status `ready` deltaP `9.5931` edge `0.2886` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2662` n `116` status `ready` deltaP `-3.025` edge `-0.0491` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.3033` n `114` status `ready` deltaP `-3.061` edge `-0.0355` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5638` n `116` status `ready` deltaP `-11.6117` edge `0.0115` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6107` n `116` status `ready` deltaP `-4.9453` edge `0.0253` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0237` n `116` status `ready` deltaP `-12.0374` edge `-0.0044` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3634` n `116` status `ready` deltaP `-3.874` edge `-0.0735` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.406` n `116` status `ready` deltaP `-10.7548` edge `-0.0356` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8128` n `116` status `ready` deltaP `-9.0337` edge `-0.0449` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.9656` n `114` status `ready` deltaP `-7.3374` edge `-0.265` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.471` n `114` status `ready` deltaP `-0.2832` edge `-0.5177` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.9406` n `116` status `ready` deltaP `-5.2249` edge `-0.0584` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
