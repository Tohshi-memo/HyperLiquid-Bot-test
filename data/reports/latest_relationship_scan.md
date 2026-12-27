# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T06:37:35.068125+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11624`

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

- `news_risk_high->unknown_24h` score `917.1221` n `52` status `ready` deltaP `6.7708` edge `76.3817` maxDD `0.0`
- `market_context_high->equity_24h` score `8.5025` n `70` status `ready` deltaP `35.3125` edge `0.7149` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `8.4374` n `74` status `ready` deltaP `-3.9569` edge `0.7571` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.3951` n `70` status `ready` deltaP `39.8015` edge `0.0581` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3649` n `52` status `ready` deltaP `26.6159` edge `-0.0226` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0925` n `74` status `ready` deltaP `20.3197` edge `-0.0012` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8431` n `70` status `ready` deltaP `15.3522` edge `0.1052` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_24h` score `0.714` n `52` status `ready` deltaP `14.6902` edge `0.0139` maxDD `-0.1871`
- `news_risk_high->fx_1h` score `0.5778` n `74` status `ready` deltaP `10.8108` edge `0.0019` maxDD `-0.0655`
- `market_context_high->equity_4h` score `0.5319` n `113` status `ready` deltaP `12.7765` edge `0.1208` maxDD `-7.932`
- `market_context_high->metal_1h` score `0.4013` n `125` status `ready` deltaP `13.0599` edge `0.0084` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.3832` n `113` status `ready` deltaP `11.4343` edge `0.0182` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.2303` n `52` status `ready` deltaP `13.0742` edge `0.0616` maxDD `-2.2057`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.8707` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.0039` n `125` status `ready` deltaP `10.4491` edge `0.0016` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2703` n `74` status `ready` deltaP `5.5511` edge `0.0269` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.5576` n `113` status `ready` deltaP `1.175` edge `0.0132` maxDD `-0.7333`
- `news_risk_high->crypto_major_1h` score `-0.6598` n `74` status `ready` deltaP `2.5571` edge `-0.0066` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
