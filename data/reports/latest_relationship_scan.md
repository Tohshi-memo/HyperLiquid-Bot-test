# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T18:24:13.049312+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8120`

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

- `market_context_high->unknown_4h` score `288.539` n `116` status `ready` deltaP `0.8674` edge `24.0458` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6633` n `116` status `ready` deltaP `30.4538` edge `0.1946` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3982` n `116` status `ready` deltaP `11.5786` edge `0.0022` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0207` n `116` status `ready` deltaP `10.0557` edge `0.0013` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2298` n `116` status `ready` deltaP `17.6605` edge `0.0325` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4311` n `116` status `ready` deltaP `10.5078` edge `0.3518` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.5867` n `116` status `ready` deltaP `0.7663` edge `-0.0013` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6194` n `116` status `ready` deltaP `-2.8443` edge `-0.0043` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.703` n `116` status `ready` deltaP `-5.0898` edge `-0.005` maxDD `-0.4295`
- `market_context_high->equity_24h` score `-0.8827` n `116` status `ready` deltaP `5.2802` edge `-0.0891` maxDD `-0.2397`
- `market_context_high->metal_1h` score `-1.0325` n `116` status `ready` deltaP `-7.7173` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3838` n `116` status `ready` deltaP `-4.3723` edge `-0.0552` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5101` n `116` status `ready` deltaP `-11.7641` edge `0.0194` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5249` n `116` status `ready` deltaP `-4.3465` edge `0.0323` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1143` n `116` status `ready` deltaP `-14.0191` edge `-0.0028` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3434` n `116` status `ready` deltaP `-5.0935` edge `-0.0628` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7542` n `116` status `ready` deltaP `-9.1834` edge `-0.0364` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9482` n `116` status `ready` deltaP `-15.328` edge `-0.0503` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4272` n `116` status `ready` deltaP `-0.0778` edge `-0.1852` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.1649` n `116` status `ready` deltaP `-2.1073` edge `0.241` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
