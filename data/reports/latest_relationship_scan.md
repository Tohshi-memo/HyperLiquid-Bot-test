# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T22:52:26.481112+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `41.4442` n `98` status `ready` deltaP `1.3129` edge `3.4516` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `3.058` n `80` status `ready` deltaP `31.25` edge `0.0465` maxDD `0.0`
- `market_context_high->equity_24h` score `1.7528` n `80` status `ready` deltaP `12.6042` edge `0.0817` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5336` n `80` status `ready` deltaP `10.0` edge `0.0305` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3734` n `110` status `ready` deltaP `8.9194` edge `0.0` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0104` n `80` status `ready` deltaP `10.6597` edge `0.0162` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6658` n `110` status `ready` deltaP `-4.5237` edge `-0.004` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.8451` n `110` status `ready` deltaP `-1.6467` edge `-0.0033` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.8504` n `98` status `ready` deltaP `1.0547` edge `-0.0069` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.1035` n `110` status `ready` deltaP `-2.9722` edge `-0.0286` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.2667` n `110` status `ready` deltaP `-5.4654` edge `-0.0064` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-1.272` n `98` status `ready` deltaP `-4.5514` edge `0.0014` maxDD `-0.8313`
- `market_context_high->equity_4h` score `-1.3519` n `98` status `ready` deltaP `-3.4128` edge `0.0531` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4752` n `80` status `ready` deltaP `1.6667` edge `-0.0955` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.7025` n `98` status `ready` deltaP `-16.4323` edge `0.0258` maxDD `-1.0946`
- `market_context_high->crypto_major_1h` score `-1.9409` n `110` status `ready` deltaP `-7.7109` edge `0.0014` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9455` n `98` status `ready` deltaP `-11.9276` edge `0.0049` maxDD `-0.984`
- `market_context_high->crypto_major_4h` score `-2.2158` n `98` status `ready` deltaP `5.7803` edge `0.1545` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.0953` n `110` status `ready` deltaP `-10.7812` edge `-0.0686` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.4238` n `98` status `ready` deltaP `-9.7125` edge `-0.2159` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
