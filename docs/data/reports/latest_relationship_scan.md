# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T11:07:27.037286+00:00`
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

- `market_context_high->unknown_4h` score `227.0748` n `116` status `ready` deltaP `0.7149` edge `18.9248` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.699` n `116` status `ready` deltaP `29.7594` edge `0.2022` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2557` n `116` status `ready` deltaP `9.0337` edge `0.0009` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1946` n `116` status `ready` deltaP `7.3118` edge `-0.0027` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2831` n `116` status `ready` deltaP `16.966` edge `0.0303` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.661` n `116` status `ready` deltaP `-4.1916` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7378` n `116` status `ready` deltaP `-4.3413` edge `-0.0095` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9756` n `116` status `ready` deltaP `-6.8191` edge `-0.0169` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.0674` n `116` status `ready` deltaP `-1.8379` edge `-0.024` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.3161` n `116` status `ready` deltaP `-3.025` edge `-0.0555` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-1.3305` n `116` status `ready` deltaP `7.6114` edge `0.2558` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-1.6497` n `116` status `ready` deltaP `-4.6459` edge `0.0183` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7273` n `116` status `ready` deltaP `-14.0507` edge `0.0068` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1246` n `116` status `ready` deltaP `-13.2569` edge `-0.0092` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.6434` n `116` status `ready` deltaP `-3.874` edge `-0.1094` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.819` n `116` status `ready` deltaP `-8.884` edge `-0.0467` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.8795` n `116` status `ready` deltaP `-14.1085` edge `-0.0527` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-4.3297` n `116` status `ready` deltaP `1.808` edge `-0.3532` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.8995` n `116` status `ready` deltaP `-1.4667` edge `-0.2153` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.085` n `116` status `ready` deltaP `-6.292` edge `-0.0698` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
