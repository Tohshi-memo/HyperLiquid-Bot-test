# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T10:07:37.463030+00:00`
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

- `market_context_high->unknown_4h` score `297.8765` n `116` status `ready` deltaP `1.1722` edge `24.8219` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.4582` n `116` status `ready` deltaP `36.0094` edge `0.2238` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.8687` n `116` status `ready` deltaP `13.709` edge `0.4971` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.515` n `116` status `ready` deltaP `8.2316` edge `0.0077` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4838` n `116` status `ready` deltaP `13.0756` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1191` n `116` status `ready` deltaP `12.1899` edge `0.005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1149` n `116` status `ready` deltaP `22.1744` edge `0.0466` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2131` n `116` status `ready` deltaP `3.8913` edge `0.009` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5236` n `116` status `ready` deltaP `-1.0479` edge `-0.004` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.675` n `116` status `ready` deltaP `-4.6407` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0005` n `116` status `ready` deltaP `-7.2682` edge `-0.0171` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0236` n `116` status `ready` deltaP `-2.101` edge `0.0816` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.2706` n `116` status `ready` deltaP `-7.9531` edge `0.0247` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2887` n `116` status `ready` deltaP `-3.9232` edge `-0.046` maxDD `-3.7783`
- `market_context_high->crypto_major_24h` score `-1.9938` n `116` status `ready` deltaP `8.6566` edge `0.704` maxDD `-63.3858`
- `market_context_high->index_4h` score `-2.0841` n `116` status `ready` deltaP `-13.4094` edge `-0.003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.242` n `116` status `ready` deltaP `-4.1789` edge `-0.0559` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3799` n `116` status `ready` deltaP `-8.1355` edge `0.0046` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.004` n `116` status `ready` deltaP `-15.7853` edge `-0.0519` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9979` n `116` status `ready` deltaP `-1.4667` edge `-0.2235` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
