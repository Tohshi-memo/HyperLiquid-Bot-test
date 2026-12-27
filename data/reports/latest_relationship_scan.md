# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T06:52:32.502436+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11662`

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

- `news_risk_high->unknown_24h` score `925.1849` n `53` status `ready` deltaP `6.7708` edge `77.0536` maxDD `0.0`
- `market_context_high->equity_24h` score `8.4741` n `69` status `ready` deltaP `35.1676` edge `0.7135` maxDD `-17.009`
- `market_context_high->unknown_4h` score `6.4399` n `113` status `ready` deltaP `3.1931` edge `0.5243` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `4.481` n `74` status `ready` deltaP `-3.9569` edge `0.4274` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.3705` n `69` status `ready` deltaP `39.5531` edge `0.0577` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3994` n `53` status `ready` deltaP `26.9425` edge `-0.0219` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0925` n `74` status `ready` deltaP `20.3197` edge `-0.0012` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.8301` n `69` status `ready` deltaP `14.9381` edge `0.1063` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7781` n `74` status `ready` deltaP `17.7406` edge `0.0045` maxDD `-0.3012`
- `market_context_high->equity_4h` score `0.6584` n `113` status `ready` deltaP `13.5091` edge `0.1221` maxDD `-7.9168`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->fx_24h` score `0.5556` n `53` status `ready` deltaP `13.4565` edge `0.0133` maxDD `-0.2035`
- `market_context_high->metal_1h` score `0.4013` n `125` status `ready` deltaP `13.0599` edge `0.0084` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.3856` n `113` status `ready` deltaP `11.4343` edge `0.0184` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.1318` n `53` status `ready` deltaP `12.1594` edge `0.0603` maxDD `-2.2907`
- `news_risk_high->metal_1h` score `0.1017` n `74` status `ready` deltaP `5.8707` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.0039` n `125` status `ready` deltaP `10.4491` edge `0.0016` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.268` n `74` status `ready` deltaP `5.5511` edge `0.0272` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.5564` n `113` status `ready` deltaP `1.175` edge `0.0133` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
