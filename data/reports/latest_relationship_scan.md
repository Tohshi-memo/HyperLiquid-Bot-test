# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T04:37:35.560950+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11698`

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

- `news_risk_high->unknown_24h` score `928.9663` n `51` status `ready` deltaP `6.7591` edge `77.3688` maxDD `0.0`
- `news_risk_high->unknown_1h` score `15.089` n `74` status `ready` deltaP `-3.6575` edge `1.3094` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5458` n `78` status `ready` deltaP `36.2596` edge `0.7122` maxDD `-17.009`
- `market_context_high->index_24h` score `3.5098` n `78` status `ready` deltaP `41.1145` edge `0.0589` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3065` n `51` status `ready` deltaP `26.2004` edge `-0.0247` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0949` n `74` status `ready` deltaP `20.3197` edge `-0.001` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9814` n `78` status `ready` deltaP `18.2065` edge `0.1039` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8965` n `51` status `ready` deltaP `16.0601` edge `0.0156` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6521` n `74` status `ready` deltaP `11.709` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.3724` n `113` status `ready` deltaP `11.4343` edge `0.0173` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.2972` n `125` status `ready` deltaP `11.7593` edge `0.0084` maxDD `-0.9622`
- `news_risk_high->commodity_24h` score `0.255` n `51` status `ready` deltaP `12.8963` edge `0.0608` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1181` n `74` status `ready` deltaP `6.1701` edge `-0.0024` maxDD `-0.221`
- `market_context_high->equity_4h` score `0.0405` n `113` status `ready` deltaP `9.8465` edge `0.1178` maxDD `-8.0722`
- `market_context_high->index_1h` score `0.032` n `125` status `ready` deltaP `11.0994` edge `0.0017` maxDD `-0.7271`
- `market_context_high->index_4h` score `-0.1976` n `113` status `ready` deltaP `5.5701` edge `0.0139` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.2485` n `74` status `ready` deltaP `5.8505` edge `0.0277` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3496` n `74` status `ready` deltaP `-2.4033` edge `-0.0016` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.5204` n `113` status `ready` deltaP `5.9383` edge `0.0766` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
