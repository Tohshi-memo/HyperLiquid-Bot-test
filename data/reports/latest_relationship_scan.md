# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T22:37:34.240137+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12369`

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

- `news_risk_high->unknown_24h` score `831.9969` n `74` status `ready` deltaP `2.9514` edge `69.3134` maxDD `0.0`
- `risk_on_high->unknown_4h` score `512.6522` n `30` status `ready` deltaP `11.4329` edge `42.6448` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `512.6522` n `30` status `ready` deltaP `11.4329` edge `42.6448` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.5998` n `158` status `ready` deltaP `5.7367` edge `11.854` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `103.509` n `78` status `ready` deltaP `-0.8948` edge `8.6467` maxDD `-0.5323`
- `risk_on_high->unknown_1h` score `28.3379` n `42` status `ready` deltaP `3.5287` edge `2.3608` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.3379` n `42` status `ready` deltaP `3.5287` edge `2.3608` maxDD `-1.1601`
- `market_context_high->equity_24h` score `6.3818` n `78` status `ready` deltaP `33.7339` edge `0.5487` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `4.0473` n `78` status `ready` deltaP `15.8521` edge `0.4334` maxDD `-13.1443`
- `market_context_high->crypto_major_24h` score `3.8762` n `78` status `ready` deltaP `17.922` edge `0.3257` maxDD `-7.1066`
- `news_risk_high->unknown_1h` score `3.437` n `74` status `ready` deltaP `-3.8072` edge `0.3394` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.1341` n `78` status `ready` deltaP `38.6085` edge `0.0443` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.7158` n `78` status `ready` deltaP `19.3376` edge `0.1014` maxDD `-2.9868`
- `market_context_high->equity_4h` score `1.1431` n `158` status `ready` deltaP `14.4238` edge `0.1074` maxDD `-5.9976`
- `news_risk_high->metal_4h` score `0.9738` n `74` status `ready` deltaP `18.4904` edge `0.0011` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.9048` n `74` status `ready` deltaP `22.56` edge `-0.0339` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.7842` n `158` status `ready` deltaP `16.1469` edge `0.0202` maxDD `-2.3332`
- `news_risk_high->fx_4h` score `0.7429` n `74` status `ready` deltaP `17.4357` edge `0.0036` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6605` n `74` status `ready` deltaP `11.8587` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5844` n `158` status `ready` deltaP `12.3398` edge `0.0131` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
