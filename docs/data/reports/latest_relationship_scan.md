# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T17:22:34.543563+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9039`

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

- `market_context_high->unknown_24h` score `961.875` n `33` status `ready` deltaP `3.4722` edge `80.1331` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.866` n `39` status `ready` deltaP `5.4175` edge `72.8766` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3931` n `39` status `ready` deltaP `-4.2201` edge `54.9873` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `222.1089` n `38` status `ready` deltaP `-2.6797` edge `18.5764` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `186.0321` n `38` status `ready` deltaP `5.6177` edge `15.4844` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.2366` n `33` status `ready` deltaP `24.4634` edge `1.0893` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.3278` n `33` status `ready` deltaP `22.5537` edge `0.8719` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.9686` n `33` status `ready` deltaP `20.786` edge `0.444` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.6421` n `33` status `ready` deltaP `36.5846` edge `0.2581` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.5641` n `33` status `ready` deltaP `25.0474` edge `0.1718` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.84` n `33` status `ready` deltaP `29.0404` edge `0.0676` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.4151` n `39` status `ready` deltaP `28.6592` edge `0.1448` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.3668` n `38` status `ready` deltaP `26.0794` edge `0.0464` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.2894` n `38` status `ready` deltaP `15.5531` edge `0.0262` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1752` n `39` status `ready` deltaP `18.7735` edge `0.0074` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.0544` n `39` status `ready` deltaP `17.2217` edge `0.0072` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9389` n `38` status `ready` deltaP `12.163` edge `0.0796` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4902` n `39` status `ready` deltaP `10.6786` edge `0.0248` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2359` n `39` status `ready` deltaP `8.0762` edge `0.0021` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.0038` n `38` status `ready` deltaP `7.4374` edge `-0.0022` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
