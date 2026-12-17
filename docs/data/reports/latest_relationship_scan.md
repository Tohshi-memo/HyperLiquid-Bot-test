# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T17:07:27.930887+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9023`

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

- `market_context_high->unknown_24h` score `961.8678` n `33` status `ready` deltaP `3.4722` edge `80.1325` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.801` n `39` status `ready` deltaP `5.265` edge `72.8722` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3859` n `39` status `ready` deltaP `-4.2201` edge `54.9867` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `239.8086` n `37` status `ready` deltaP `-0.5562` edge `20.0307` maxDD `-1.7684`
- `market_context_high->unknown_1h` score `185.9721` n `38` status `ready` deltaP `5.468` edge `15.4804` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.4185` n `33` status `ready` deltaP `24.637` edge `1.1033` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.5589` n `33` status `ready` deltaP `22.7273` edge `0.89` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.1445` n `33` status `ready` deltaP `20.9596` edge `0.4575` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.6761` n `33` status `ready` deltaP `36.7582` edge `0.2613` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.6056` n `33` status `ready` deltaP `25.221` edge `0.1741` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.8683` n `33` status `ready` deltaP `29.214` edge `0.0688` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.4491` n `39` status `ready` deltaP `28.8328` edge `0.148` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.3896` n `38` status `ready` deltaP `26.0794` edge `0.0483` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3062` n `38` status `ready` deltaP `15.7028` edge `0.0266` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1764` n `39` status `ready` deltaP `18.7735` edge `0.0075` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.0604` n `39` status `ready` deltaP `17.2217` edge `0.0077` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0406` n `37` status `ready` deltaP `13.7278` edge `0.0822` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.491` n `39` status `ready` deltaP `10.6786` edge `0.0249` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2452` n `39` status `ready` deltaP `8.2259` edge `0.0023` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.0852` n `37` status `ready` deltaP `9.0022` edge `-0.0022` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
