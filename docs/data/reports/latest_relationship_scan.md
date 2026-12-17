# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T15:07:35.054441+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8856`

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

- `market_context_high->unknown_24h` score `961.767` n `33` status `ready` deltaP `3.4722` edge `80.1241` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.3634` n `39` status `ready` deltaP `4.6553` edge `72.8398` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.2851` n `39` status `ready` deltaP `-4.2201` edge `54.9783` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.5826` n `33` status `ready` deltaP `9.3173` edge `26.7427` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.809` n `38` status `ready` deltaP `4.8692` edge `15.4708` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.7404` n `33` status `ready` deltaP `26.0259` edge `1.2042` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.2612` n `33` status `ready` deltaP `24.1162` edge `1.0226` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.6128` n `33` status `ready` deltaP `22.3485` edge `0.5706` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.9483` n `33` status `ready` deltaP `26.6099` edge `0.1934` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.9379` n `33` status `ready` deltaP `38.1471` edge `0.2856` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.1114` n `33` status `ready` deltaP `30.6029` edge `0.0798` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.7108` n `39` status `ready` deltaP `30.2217` edge `0.1723` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5191` n `38` status `ready` deltaP `26.6782` edge `0.0551` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3266` n `38` status `ready` deltaP `15.8525` edge `0.0273` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3103` n `33` status `ready` deltaP `17.2949` edge `0.093` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2044` n `39` status `ready` deltaP `19.0784` edge `0.0078` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.173` n `39` status `ready` deltaP `17.9839` edge `0.012` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4398` n `39` status `ready` deltaP `10.0688` edge `0.0224` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.4253` n `33` status `ready` deltaP `9.8254` edge `0.0184` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2842` n `39` status `ready` deltaP `8.8247` edge `0.0033` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
