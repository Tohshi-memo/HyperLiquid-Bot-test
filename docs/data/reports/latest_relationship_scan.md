# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T05:52:48.707096+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11690`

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

- `news_risk_high->unknown_24h` score `912.6115` n `51` status `ready` deltaP `6.7591` edge `76.0059` maxDD `0.0`
- `news_risk_high->unknown_1h` score `12.4874` n `74` status `ready` deltaP `-3.8072` edge `1.0936` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5867` n `73` status `ready` deltaP `35.645` edge `0.7197` maxDD `-17.009`
- `market_context_high->index_24h` score `3.4592` n `73` status `ready` deltaP `40.4074` edge `0.0594` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3125` n `51` status `ready` deltaP `26.2004` edge `-0.0242` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0937` n `74` status `ready` deltaP `20.3197` edge `-0.0011` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.915` n `73` status `ready` deltaP `16.4502` edge `0.1071` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8893` n `51` status `ready` deltaP `16.0601` edge `0.015` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6018` n `74` status `ready` deltaP `11.1102` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.4025` n `125` status `ready` deltaP `13.0599` edge `0.0085` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.3784` n `113` status `ready` deltaP `11.4343` edge `0.0178` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.311` n `51` status `ready` deltaP `13.7628` edge `0.0622` maxDD `-2.1263`
- `market_context_high->equity_4h` score `0.1513` n `113` status `ready` deltaP `10.579` edge `0.1179` maxDD `-8.0654`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.8707` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.0026` n `125` status `ready` deltaP `10.4491` edge `0.0016` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2602` n `74` status `ready` deltaP `5.7008` edge `0.0272` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.4978` n `113` status `ready` deltaP `1.9075` edge `0.0133` maxDD `-0.7333`
- `news_risk_high->crypto_major_1h` score `-0.6661` n `74` status `ready` deltaP `2.5571` edge `-0.0074` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
