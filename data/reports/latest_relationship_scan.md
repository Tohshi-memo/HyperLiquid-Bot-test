# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T19:37:31.011163+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7776`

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

- `market_context_high->unknown_4h` score `153.506` n `116` status `ready` deltaP `0.41` edge `12.7961` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.7145` n `101` status `ready` deltaP `28.223` edge `0.1304` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3779` n `116` status `ready` deltaP `11.2792` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1608` n `116` status `ready` deltaP `7.6167` edge `-0.0004` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5968` n `116` status `ready` deltaP `-2.0958` edge `-0.0064` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6517` n `116` status `ready` deltaP `-4.1916` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.6686` n `101` status `ready` deltaP `11.9533` edge `0.0143` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9234` n `116` status `ready` deltaP `-6.37` edge `-0.0132` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9452` n `116` status `ready` deltaP `9.4407` edge `0.293` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1808` n `101` status `ready` deltaP `-1.2909` edge `-0.0371` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3036` n `116` status `ready` deltaP `-3.4741` edge `-0.0509` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5394` n `116` status `ready` deltaP `-11.3068` edge `0.0126` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7003` n `116` status `ready` deltaP `-5.6938` edge `0.0188` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9036` n `116` status `ready` deltaP `-10.2082` edge `-0.0012` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1887` n `116` status `ready` deltaP `-2.9594` edge `-0.0572` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3696` n `116` status `ready` deltaP `-10.45` edge `-0.0346` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.9086` n `116` status `ready` deltaP `-9.7822` edge `-0.0522` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.2979` n `101` status `ready` deltaP `-12.5396` edge `-0.2842` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.043` n `116` status `ready` deltaP `-5.5298` edge `-0.0695` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.0669` n `101` status `ready` deltaP `1.3132` edge `-0.578` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
