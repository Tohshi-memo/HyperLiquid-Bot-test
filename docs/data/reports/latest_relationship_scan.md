# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T03:22:27.530763+00:00`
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

- `market_context_high->unknown_4h` score `169.9524` n `116` status `ready` deltaP `0.7149` edge `14.1646` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.023` n `116` status `ready` deltaP `29.7594` edge `0.2292` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3554` n `116` status `ready` deltaP `10.8301` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1663` n `116` status `ready` deltaP `7.6167` edge `-0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3242` n `116` status `ready` deltaP `16.4452` edge `0.0285` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6548` n `116` status `ready` deltaP `-4.1916` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6833` n `116` status `ready` deltaP `-3.4431` edge `-0.0085` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.8354` n `116` status `ready` deltaP `-4.873` edge `-0.0119` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.8633` n `116` status `ready` deltaP `10.3553` edge `0.2974` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2334` n `116` status `ready` deltaP `-2.7256` edge `-0.0469` maxDD `-3.7783`
- `market_context_high->index_24h` score `-1.2544` n `116` status `ready` deltaP `-2.7059` edge `-0.0338` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.6037` n `116` status `ready` deltaP `-4.6459` edge `0.0242` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6623` n `116` status `ready` deltaP `-12.8312` edge `0.007` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0893` n `116` status `ready` deltaP `-13.1045` edge `-0.0057` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3658` n `116` status `ready` deltaP `-10.2975` edge `-0.0353` maxDD `-2.1226`
- `market_context_high->equity_4h` score `-2.4094` n `116` status `ready` deltaP `-3.874` edge `-0.0794` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7824` n `116` status `ready` deltaP `-8.7343` edge `-0.043` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.7792` n `116` status `ready` deltaP `-6.3278` edge `-0.2562` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.1304` n `116` status `ready` deltaP `0.4191` edge `-0.494` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6052` n `116` status `ready` deltaP `-3.3957` edge `-0.0276` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
