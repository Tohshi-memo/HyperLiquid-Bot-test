# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T12:22:30.630625+00:00`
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

- `market_context_high->unknown_4h` score `248.4612` n `116` status `ready` deltaP `0.7149` edge `20.707` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6282` n `116` status `ready` deltaP `29.7594` edge `0.1963` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1977` n `116` status `ready` deltaP `7.3118` edge `-0.0031` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.28` n `116` status `ready` deltaP `16.966` edge `0.0307` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.6883` n `116` status `ready` deltaP `-4.6407` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7074` n `116` status `ready` deltaP `-3.8922` edge `-0.0086` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.9524` n `116` status `ready` deltaP `-0.9698` edge `-0.0202` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.9928` n `116` status `ready` deltaP `-7.1185` edge `-0.0171` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.3319` n `116` status `ready` deltaP `7.7639` edge `0.2546` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.3784` n `116` status `ready` deltaP `-3.4741` edge `-0.0605` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6964` n `116` status `ready` deltaP `-5.095` edge `0.0153` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7125` n `116` status `ready` deltaP `-14.0507` edge `0.0087` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1593` n `116` status `ready` deltaP `-13.7142` edge `-0.0106` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7834` n `116` status `ready` deltaP `-4.3314` edge `-0.1243` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.8821` n `116` status `ready` deltaP `-9.4828` edge `-0.0508` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0076` n `116` status `ready` deltaP `-14.8707` edge `-0.0583` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.7431` n `116` status `ready` deltaP `2.676` edge `-0.3101` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.7341` n `116` status `ready` deltaP `-0.5987` edge `-0.2073` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.176` n `116` status `ready` deltaP `-6.9018` edge `-0.0774` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
