# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T23:37:29.274253+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7822`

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

- `market_context_high->unknown_4h` score `175.2392` n `116` status `ready` deltaP `0.41` edge `14.6072` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.0384` n `114` status `ready` deltaP `29.5779` edge `0.2317` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3476` n `116` status `ready` deltaP `10.6804` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1703` n `116` status `ready` deltaP `7.4642` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2635` n `114` status `ready` deltaP `17.5987` edge `0.0286` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5875` n `116` status `ready` deltaP `-1.9461` edge `-0.0062` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6431` n `116` status `ready` deltaP `-4.0419` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8744` n `116` status `ready` deltaP `-5.4718` edge `-0.0129` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9778` n `116` status `ready` deltaP `9.5931` edge `0.2878` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2147` n `116` status `ready` deltaP `-2.5759` edge `-0.0455` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2611` n `114` status `ready` deltaP `-2.7138` edge `-0.0343` maxDD `-0.2158`
- `market_context_high->commodity_4h` score `-1.5299` n `116` status `ready` deltaP `-11.1544` edge `0.0128` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5701` n `116` status `ready` deltaP `-4.4962` edge `0.0275` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.0047` n `116` status `ready` deltaP `-11.7325` edge `-0.004` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3572` n `116` status `ready` deltaP `-3.874` edge `-0.0727` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4084` n `116` status `ready` deltaP `-10.7548` edge `-0.0358` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7987` n `116` status `ready` deltaP `-8.884` edge `-0.0441` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.9963` n `114` status `ready` deltaP `-7.511` edge `-0.2664` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.3683` n `114` status `ready` deltaP `-0.1096` edge `-0.5103` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.9757` n `116` status `ready` deltaP `-5.2249` edge `-0.0629` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
