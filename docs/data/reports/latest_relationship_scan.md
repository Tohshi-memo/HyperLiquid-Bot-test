# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T17:22:30.391496+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8124`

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

- `market_context_high->unknown_4h` score `285.6266` n `116` status `ready` deltaP `0.8674` edge `23.8031` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6681` n `116` status `ready` deltaP `30.4538` edge `0.195` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.374` n `116` status `ready` deltaP `11.1295` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0333` n `116` status `ready` deltaP `9.9033` edge `0.0007` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2314` n `116` status `ready` deltaP `17.6605` edge `0.0323` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.5595` n `116` status `ready` deltaP `9.898` edge `0.3394` maxDD `-24.836`
- `market_context_high->commodity_1h` score `-0.6022` n `116` status `ready` deltaP `-2.5449` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.6083` n `116` status `ready` deltaP `0.7663` edge `-0.0031` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.7085` n `116` status `ready` deltaP `-5.0898` edge `-0.0057` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0418` n `116` status `ready` deltaP `-7.7173` edge `-0.0194` maxDD `-1.0176`
- `market_context_high->equity_24h` score `-1.222` n `116` status `ready` deltaP `4.7594` edge `-0.1139` maxDD `-0.2397`
- `market_context_high->equity_1h` score `-1.4446` n `116` status `ready` deltaP `-4.3723` edge `-0.063` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5243` n `116` status `ready` deltaP `-11.9166` edge `0.0186` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5803` n `116` status `ready` deltaP `-4.6459` edge `0.0272` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1221` n `116` status `ready` deltaP `-14.0191` edge `-0.0038` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4112` n `116` status `ready` deltaP `-5.0935` edge `-0.0715` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8142` n `116` status `ready` deltaP `-9.6325` edge `-0.0411` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0158` n `116` status `ready` deltaP `-15.6329` edge `-0.0539` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4236` n `116` status `ready` deltaP `-0.0778` edge `-0.1849` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.3648` n `116` status `ready` deltaP `-2.8017` edge `0.22` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
