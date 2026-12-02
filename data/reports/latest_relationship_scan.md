# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T05:22:25.328623+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8260`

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

- `market_context_high->unknown_4h` score `186.87` n `116` status `ready` deltaP `0.7149` edge `15.5744` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9738` n `116` status `ready` deltaP `29.7594` edge `0.2251` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.339` n `116` status `ready` deltaP `10.5307` edge `0.0016` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.152` n `116` status `ready` deltaP `7.9216` edge `-0.0013` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3544` n `116` status `ready` deltaP `15.9244` edge `0.0281` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6392` n `116` status `ready` deltaP `-3.8922` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6825` n `116` status `ready` deltaP `-3.4431` edge `-0.0084` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9079` n `116` status `ready` deltaP `-5.7712` edge `-0.0152` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9802` n `116` status `ready` deltaP `9.5931` edge `0.2875` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.2304` n `116` status `ready` deltaP `-2.7059` edge `-0.0318` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2747` n `116` status `ready` deltaP `-3.025` edge `-0.0502` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6761` n `116` status `ready` deltaP `-5.2447` edge `0.0189` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7538` n `116` status `ready` deltaP `-14.0507` edge `0.0034` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0878` n `116` status `ready` deltaP `-13.1045` edge `-0.0055` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4211` n `116` status `ready` deltaP `-3.874` edge `-0.0809` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4882` n `116` status `ready` deltaP `-11.2122` edge `-0.0394` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7754` n `116` status `ready` deltaP `-8.5846` edge `-0.0431` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.5692` n `116` status `ready` deltaP `-5.1125` edge `-0.2468` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.7757` n `116` status `ready` deltaP `0.5927` edge `-0.4656` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.5974` n `116` status `ready` deltaP `-3.3957` edge `-0.0266` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
