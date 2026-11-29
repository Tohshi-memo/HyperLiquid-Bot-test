# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T23:07:25.422116+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8714`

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

- `market_context_high->commodity_24h` score `2.6724` n `67` status `ready` deltaP `31.7371` edge `0.0497` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.9893` n `67` status `ready` deltaP `15.7702` edge `0.0803` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7017` n `67` status `ready` deltaP `15.8116` edge `0.0112` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4617` n `67` status `ready` deltaP `13.166` edge `0.0034` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3382` n `82` status `ready` deltaP `9.7342` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0251` n `82` status `ready` deltaP `5.4878` edge `0.0051` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3503` n `82` status `ready` deltaP `1.3692` edge `0.0018` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3762` n `82` status `ready` deltaP `-1.1976` edge `0.006` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.666` n `82` status `ready` deltaP `-4.2573` edge `-0.0058` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8134` n `67` status `ready` deltaP `4.7341` edge `-0.0311` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9524` n `82` status `ready` deltaP `-0.4573` edge `-0.0027` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2262` n `82` status `ready` deltaP `-4.0419` edge `-0.0372` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1925` n `82` status `ready` deltaP `-24.0854` edge `0.014` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3446` n `82` status `ready` deltaP `-16.7682` edge `-0.014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8586` n `82` status `ready` deltaP `-11.4329` edge `-0.0866` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.8888` n `82` status `ready` deltaP `-9.7561` edge `-0.0602` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.5213` n `82` status `ready` deltaP `-5.9451` edge `-0.0629` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.9672` n `82` status `ready` deltaP `-14.5502` edge `-0.1439` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.3708` n `82` status `ready` deltaP `-23.4756` edge `-0.4084` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3445` n `67` status `ready` deltaP `-27.9928` edge `-0.4081` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
