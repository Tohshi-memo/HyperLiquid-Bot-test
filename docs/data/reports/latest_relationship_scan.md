# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T22:07:28.828701+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9044`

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

- `market_context_high->commodity_24h` score `2.7756` n `67` status `ready` deltaP `31.7371` edge `0.0583` maxDD `-2.4199`
- `market_context_high->equity_24h` score `1.5393` n `67` status `ready` deltaP `15.7702` edge `0.0428` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.7488` n `67` status `ready` deltaP `16.506` edge `0.0126` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4185` n `67` status `ready` deltaP `13.166` edge `-0.0002` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3304` n `82` status `ready` deltaP `9.5845` edge `0.0006` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0191` n `82` status `ready` deltaP `5.4878` edge `0.0046` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3559` n `82` status `ready` deltaP `-1.0479` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.3893` n `82` status `ready` deltaP `0.9201` edge `-0.0002` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6909` n `82` status `ready` deltaP `-4.7064` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8763` n `67` status `ready` deltaP `4.2133` edge `-0.0357` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.0144` n `82` status `ready` deltaP `-1.0671` edge `-0.0038` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2745` n `82` status `ready` deltaP `-4.491` edge `-0.0404` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1721` n `82` status `ready` deltaP `-23.933` edge `0.0156` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3723` n `82` status `ready` deltaP `-17.2256` edge `-0.0145` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.9119` n `82` status `ready` deltaP `-11.7378` edge `-0.0914` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-4.0015` n `82` status `ready` deltaP `-10.3549` edge `-0.0656` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.6071` n `82` status `ready` deltaP `-5.9451` edge `-0.0739` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-6.0559` n `82` status `ready` deltaP `-14.9993` edge `-0.1483` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.4884` n `82` status `ready` deltaP `-23.4756` edge `-0.4182` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.5062` n `67` status `ready` deltaP `-28.5137` edge `-0.4181` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
