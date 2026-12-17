# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T16:07:28.208839+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8880`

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

- `market_context_high->unknown_24h` score `961.8978` n `33` status `ready` deltaP `3.4722` edge `80.135` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.433` n `39` status `ready` deltaP `4.6553` edge `72.8456` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.4159` n `39` status `ready` deltaP `-4.2201` edge `54.9892` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.6522` n `33` status `ready` deltaP `9.3173` edge `26.7485` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8894` n `38` status `ready` deltaP `5.0189` edge `15.4765` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.1029` n `33` status `ready` deltaP `25.3315` edge `1.1557` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.4329` n `33` status `ready` deltaP `23.4217` edge `0.9582` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.8528` n `33` status `ready` deltaP `21.6541` edge `0.5119` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.8011` n `33` status `ready` deltaP `37.4527` edge `0.2727` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.7715` n `33` status `ready` deltaP `25.9154` edge `0.1833` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.985` n `33` status `ready` deltaP `29.9085` edge `0.0739` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.5741` n `39` status `ready` deltaP `29.5273` edge `0.1594` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.4831` n `38` status `ready` deltaP `26.5285` edge `0.0531` maxDD `-0.8425`
- `market_context_high->commodity_4h` score `1.3307` n `33` status `ready` deltaP `17.4474` edge `0.0946` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.3062` n `38` status `ready` deltaP `15.7028` edge `0.0266` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.2092` n `39` status `ready` deltaP `19.0784` edge `0.0082` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.093` n `39` status `ready` deltaP `17.3742` edge `0.0094` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4602` n `39` status `ready` deltaP `10.2213` edge `0.024` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.3733` n `33` status `ready` deltaP `9.2157` edge `0.0158` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2733` n `39` status `ready` deltaP `8.675` edge `0.0029` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
