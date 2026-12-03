# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T14:37:30.775707+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7386`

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

- `market_context_high->unknown_4h` score `237.183` n `116` status `ready` deltaP `0.2576` edge `19.7702` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.8203` n `116` status `ready` deltaP `37.7455` edge `0.2424` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.3954` n `116` status `ready` deltaP `13.8614` edge `0.5636` maxDD `-24.836`
- `market_context_high->equity_24h` score `1.3862` n `116` status `ready` deltaP `8.2316` edge `0.0803` maxDD `-0.2397`
- `market_context_high->crypto_major_24h` score `0.8535` n `116` status `ready` deltaP `11.7816` edge `1.0482` maxDD `-63.3858`
- `market_context_high->fx_1h` score `0.515` n `116` status `ready` deltaP `13.6744` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.169` n `116` status `ready` deltaP `13.1045` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1585` n `116` status `ready` deltaP `22.1744` edge `0.0522` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.0862` n `116` status `ready` deltaP `4.4121` edge `0.0161` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4403` n `116` status `ready` deltaP `0.1497` edge `-0.0013` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6898` n `116` status `ready` deltaP `-4.9401` edge `-0.0043` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9858` n `116` status `ready` deltaP `-6.8191` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0245` n `116` status `ready` deltaP `-1.5022` edge `0.0775` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.0893` n `116` status `ready` deltaP `-5.6666` edge `0.0327` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2778` n `116` status `ready` deltaP `-3.7735` edge `-0.0456` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0301` n `116` status `ready` deltaP `-3.5692` edge `-0.0328` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0416` n `116` status `ready` deltaP `-12.9521` edge `-0.0006` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.4829` n `116` status `ready` deltaP `-8.1355` edge `-0.0086` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1968` n `116` status `ready` deltaP `-17.3097` edge `-0.0578` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9199` n `116` status `ready` deltaP `-1.4667` edge `-0.217` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
