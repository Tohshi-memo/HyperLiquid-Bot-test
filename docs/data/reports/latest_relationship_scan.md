# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T06:07:34.017633+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11626`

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

- `news_risk_high->unknown_24h` score `911.9513` n `51` status `ready` deltaP `6.7708` edge `75.9508` maxDD `0.0`
- `news_risk_high->unknown_1h` score `12.4622` n `74` status `ready` deltaP `-3.8072` edge `1.0915` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5775` n `72` status `ready` deltaP `35.5903` edge `0.7193` maxDD `-17.009`
- `market_context_high->index_24h` score `3.4452` n `72` status `ready` deltaP `40.2777` edge `0.0591` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3234` n `51` status `ready` deltaP `26.2765` edge `-0.0238` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0925` n `74` status `ready` deltaP `20.3197` edge `-0.0012` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8906` n `72` status `ready` deltaP `16.1458` edge `0.106` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8799` n `51` status `ready` deltaP `15.9723` edge `0.0148` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.4037` n `125` status `ready` deltaP `13.0599` edge `0.0086` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.3796` n `113` status `ready` deltaP `11.4343` edge `0.0179` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.3183` n `51` status `ready` deltaP `13.8582` edge `0.0625` maxDD `-2.1263`
- `market_context_high->equity_4h` score `0.2691` n `113` status `ready` deltaP `11.3115` edge `0.1183` maxDD `-8.0362`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.8707` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.0026` n `125` status `ready` deltaP `10.4491` edge `0.0016` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2703` n `74` status `ready` deltaP `5.5511` edge `0.0269` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.5576` n `113` status `ready` deltaP `1.175` edge `0.0132` maxDD `-0.7333`
- `news_risk_high->crypto_major_1h` score `-0.6762` n `74` status `ready` deltaP `2.4074` edge `-0.0077` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
