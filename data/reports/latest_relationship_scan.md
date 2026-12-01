# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T22:52:28.945066+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7684`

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

- `market_context_high->unknown_4h` score `164.6516` n `116` status `ready` deltaP `0.41` edge `13.7249` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0888` n `114` status `ready` deltaP `29.5779` edge `0.2359` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3304` n `116` status `ready` deltaP `10.381` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1703` n `116` status `ready` deltaP `7.4642` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2611` n `114` status `ready` deltaP `17.5987` edge `0.0289` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6046` n `116` status `ready` deltaP `-2.2455` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.633` n `116` status `ready` deltaP `-3.8922` edge `-0.004` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8712` n `116` status `ready` deltaP `-5.4718` edge `-0.0125` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9786` n `116` status `ready` deltaP `9.5931` edge `0.2877` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1851` n `116` status `ready` deltaP `-2.4262` edge `-0.0427` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2038` n `114` status `ready` deltaP `-2.193` edge `-0.033` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5237` n `116` status `ready` deltaP `-11.1544` edge `0.0136` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5569` n `116` status `ready` deltaP `-4.3465` edge `0.0282` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0` n `116` status `ready` deltaP `-11.7325` edge `-0.0034` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3299` n `116` status `ready` deltaP `-3.874` edge `-0.0692` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.406` n `116` status `ready` deltaP `-10.7548` edge `-0.0356` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7941` n `116` status `ready` deltaP `-8.7343` edge `-0.0445` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.0523` n `114` status `ready` deltaP `-8.0318` edge `-0.2676` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.1947` n `114` status `ready` deltaP `0.4112` edge `-0.4993` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.0038` n `116` status `ready` deltaP `-5.2249` edge `-0.0665` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
