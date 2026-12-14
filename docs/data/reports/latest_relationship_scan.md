# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T08:07:26.619172+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11587`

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

- `market_context_high->unknown_24h` score `918.0616` n `48` status `ready` deltaP `3.125` edge `76.4843` maxDD `0.0`
- `news_risk_high->unknown_4h` score `747.2874` n `39` status `ready` deltaP `0.2345` edge `62.2796` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `382.7537` n `48` status `ready` deltaP `7.9268` edge `31.8433` maxDD `0.0`
- `market_context_high->unknown_1h` score `107.6462` n `48` status `ready` deltaP `2.3204` edge `8.9621` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.4041` n `48` status `ready` deltaP `26.0417` edge `1.0094` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.1599` n `48` status `ready` deltaP `23.0902` edge `0.8498` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.0227` n `48` status `ready` deltaP `19.0972` edge `0.8513` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3684` n `48` status `ready` deltaP `29.065` edge `0.0249` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1542` n `48` status `ready` deltaP `19.5122` edge `0.0717` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9294` n `48` status `ready` deltaP `23.0902` edge `0.1477` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.8842` n `48` status `ready` deltaP `25.6944` edge `0.0948` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7956` n `39` status `ready` deltaP `22.5571` edge `0.0334` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2913` n `48` status `ready` deltaP `13.5604` edge `0.0598` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.014` n `39` status `ready` deltaP `16.7762` edge `0.0513` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9287` n `48` status `ready` deltaP `14.757` edge `0.0162` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8552` n `48` status `ready` deltaP `6.0467` edge `0.1174` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.8248` n `39` status `ready` deltaP `14.9625` edge `0.0036` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.775` n `48` status `ready` deltaP `1.2704` edge `0.3564` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6439` n `48` status `ready` deltaP `15.0324` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.5063` n `48` status `ready` deltaP `4.753` edge `0.1011` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
