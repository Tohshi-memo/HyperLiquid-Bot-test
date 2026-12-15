# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T14:52:32.433835+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `746.8475` n `39` status `ready` deltaP `2.5211` edge `62.2277` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.9627` n `48` status `ready` deltaP `4.5139` edge `60.4668` maxDD `0.0`
- `market_context_high->unknown_4h` score `382.3139` n `48` status `ready` deltaP `10.2134` edge `31.7914` maxDD `0.0`
- `market_context_high->unknown_1h` score `167.7697` n `48` status `ready` deltaP `2.9192` edge `13.9684` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.0545` n `48` status `ready` deltaP `38.5417` edge `1.5636` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5895` n `48` status `ready` deltaP `34.5486` edge `1.3413` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `11.4305` n `48` status `ready` deltaP `29.6875` edge `1.3458` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.998` n `39` status `ready` deltaP `44.805` edge `0.3683` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.7625` n `48` status `ready` deltaP `37.5` edge `0.1287` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4872` n `48` status `ready` deltaP `23.4375` edge `0.2169` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.411` n `48` status `ready` deltaP `29.5223` edge `0.0254` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2035` n `48` status `ready` deltaP `10.315` edge `0.2013` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.0372` n `48` status `ready` deltaP `24.6528` edge `0.0426` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9187` n `48` status `ready` deltaP `17.378` edge `0.0663` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7409` n `48` status `ready` deltaP `16.1053` edge `0.0803` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5601` n `39` status `ready` deltaP `20.4229` edge `0.028` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0383` n `39` status `ready` deltaP `17.8432` edge `0.0473` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8673` n `39` status `ready` deltaP `15.4198` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7342` n `48` status `ready` deltaP `1.8801` edge `0.3471` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
