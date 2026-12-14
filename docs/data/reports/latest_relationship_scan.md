# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T10:52:32.870031+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `882.4624` n `48` status `ready` deltaP `3.125` edge `73.5177` maxDD `0.0`
- `news_risk_high->unknown_4h` score `738.5472` n `39` status `ready` deltaP `0.6918` edge `61.5482` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `374.0135` n `48` status `ready` deltaP `8.3841` edge `31.1119` maxDD `0.0`
- `market_context_high->unknown_1h` score `105.6673` n `48` status `ready` deltaP `2.6198` edge `8.7952` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.8269` n `48` status `ready` deltaP `27.9514` edge `1.0319` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.7998` n `48` status `ready` deltaP `25.0` edge `0.9191` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.8012` n `48` status `ready` deltaP `19.0972` edge `0.8229` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3538` n `48` status `ready` deltaP `28.9126` edge `0.0247` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1398` n `48` status `ready` deltaP `19.5122` edge `0.0705` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9801` n `48` status `ready` deltaP `23.0902` edge `0.1542` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9771` n `48` status `ready` deltaP `27.2569` edge `0.0963` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7812` n `39` status `ready` deltaP `22.5571` edge `0.0322` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3297` n `48` status `ready` deltaP `13.8598` edge `0.061` maxDD `-2.0741`
- `market_context_high->fx_24h` score `0.9944` n `48` status `ready` deltaP `15.2778` edge `0.0182` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9654` n `39` status `ready` deltaP `16.4713` edge `0.0471` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8102` n `39` status `ready` deltaP `14.8101` edge `0.0034` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7064` n `48` status `ready` deltaP `6.0467` edge `0.105` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.619` n `48` status `ready` deltaP `14.5833` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.5604` n `48` status `ready` deltaP `1.1179` edge `0.3299` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.5227` n `48` status `ready` deltaP `4.753` edge `0.1032` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
