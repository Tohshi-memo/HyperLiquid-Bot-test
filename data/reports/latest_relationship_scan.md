# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T11:37:35.923111+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8180`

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

- `market_context_high->unknown_4h` score `239.1444` n `116` status `ready` deltaP `0.7149` edge `19.9306` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.669` n `116` status `ready` deltaP `29.7594` edge `0.1997` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1962` n `116` status `ready` deltaP `7.3118` edge `-0.0029` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2816` n `116` status `ready` deltaP `16.966` edge `0.0305` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6789` n `116` status `ready` deltaP `-4.491` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7191` n `116` status `ready` deltaP `-4.0419` edge `-0.0091` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9967` n `116` status `ready` deltaP `-7.1185` edge `-0.0176` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.0228` n `116` status `ready` deltaP `-1.4906` edge `-0.0226` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.3508` n `116` status `ready` deltaP `7.6114` edge `0.2532` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3512` n `116` status `ready` deltaP `-3.3244` edge `-0.058` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6762` n `116` status `ready` deltaP `-4.9453` edge `0.0169` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7219` n `116` status `ready` deltaP `-14.0507` edge `0.0075` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1372` n `116` status `ready` deltaP `-13.4094` edge `-0.0098` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.6989` n `116` status `ready` deltaP `-4.0265` edge `-0.1155` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8463` n `116` status `ready` deltaP `-9.1834` edge `-0.0482` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9339` n `116` status `ready` deltaP `-14.4134` edge `-0.0552` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-4.1063` n `116` status `ready` deltaP `2.1552` edge `-0.3369` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.837` n `116` status `ready` deltaP `-1.1195` edge `-0.2124` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.1375` n `116` status `ready` deltaP `-6.5969` edge `-0.0745` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
