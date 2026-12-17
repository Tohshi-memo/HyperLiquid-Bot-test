# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T14:22:31.359940+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8854`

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

- `market_context_high->unknown_24h` score `961.5078` n `33` status `ready` deltaP `3.4722` edge `80.1025` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.266` n `39` status `ready` deltaP `4.5028` edge `72.8327` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.0259` n `39` status `ready` deltaP `-4.2201` edge `54.9567` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.4852` n `33` status `ready` deltaP `9.1648` edge `26.7356` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8414` n `38` status `ready` deltaP `5.0189` edge `15.4725` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.1925` n `33` status `ready` deltaP `26.5467` edge `1.2384` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.8909` n `33` status `ready` deltaP `24.637` edge `1.0716` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.1921` n `33` status `ready` deltaP `22.8693` edge `0.6154` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.0836` n `33` status `ready` deltaP `27.1307` edge `0.2012` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0406` n `33` status `ready` deltaP `38.6679` edge `0.2953` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2131` n `33` status `ready` deltaP `31.1238` edge `0.0848` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.8136` n `39` status `ready` deltaP `30.7425` edge `0.182` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.591` n `38` status `ready` deltaP `26.9776` edge `0.0591` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3278` n `38` status `ready` deltaP `15.8525` edge `0.0274` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3103` n `33` status `ready` deltaP `17.2949` edge `0.093` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.2444` n `39` status `ready` deltaP `18.4412` edge `0.0149` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1972` n `39` status `ready` deltaP `19.0784` edge `0.0072` maxDD `-0.1029`
- `market_context_high->metal_4h` score `0.4717` n `33` status `ready` deltaP `10.2827` edge `0.0213` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4398` n `39` status `ready` deltaP `10.0688` edge `0.0224` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3021` n `39` status `ready` deltaP `8.9744` edge `0.0046` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
