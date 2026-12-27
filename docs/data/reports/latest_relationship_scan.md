# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T09:52:30.738937+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11534`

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

- `news_risk_high->unknown_24h` score `987.8513` n `65` status `ready` deltaP `6.7708` edge `82.2758` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.7045` n `113` status `ready` deltaP `3.9256` edge `4.6248` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.714` n `57` status `ready` deltaP `33.0318` edge `0.6644` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.2998` n `74` status `ready` deltaP `-4.1066` edge `0.4133` maxDD `-1.2083`
- `market_context_high->crypto_alt_24h` score `3.4137` n `57` status `ready` deltaP `21.6009` edge `0.7294` maxDD `-30.193`
- `market_context_high->index_24h` score `3.0032` n `57` status `ready` deltaP `35.8918` edge `0.0515` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `2.7789` n `57` status `ready` deltaP `11.8056` edge `0.5944` maxDD `-20.6799`
- `market_context_high->equity_4h` score `2.2951` n `113` status `ready` deltaP `22.2993` edge `0.1509` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.6794` n `65` status `ready` deltaP `29.5566` edge `-0.016` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9595` n `57` status `ready` deltaP `13.5782` edge `0.1292` maxDD `-3.4033`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4598` n `113` status `ready` deltaP `12.1667` edge `0.0197` maxDD `-2.3332`
- `market_context_high->crypto_alt_4h` score `0.3962` n `113` status `ready` deltaP `8.1616` edge `0.1066` maxDD `-6.2396`
- `market_context_high->index_4h` score `0.3634` n `113` status `ready` deltaP `9.2326` edge `0.0154` maxDD `-0.7333`
- `market_context_high->index_1h` score `0.1013` n `125` status `ready` deltaP `11.7497` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->fx_24h` score `-0.0113` n `57` status `ready` deltaP `10.7091` edge `0.0048` maxDD `-1.5446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
