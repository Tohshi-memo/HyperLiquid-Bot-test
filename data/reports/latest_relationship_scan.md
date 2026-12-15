# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T18:07:29.439650+00:00`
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

- `news_risk_high->unknown_4h` score `744.7199` n `39` status `ready` deltaP `2.5211` edge `62.0504` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `722.6939` n `48` status `ready` deltaP `4.5139` edge `60.1944` maxDD `0.0`
- `market_context_high->unknown_4h` score `380.1863` n `48` status `ready` deltaP `10.2134` edge `31.6141` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.2108` n `48` status `ready` deltaP `3.6677` edge `13.8335` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.4051` n `48` status `ready` deltaP `40.7986` edge `1.6611` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.0337` n `48` status `ready` deltaP `31.9444` edge `1.5363` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.3717` n `48` status `ready` deltaP `36.6319` edge `1.4277` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.075` n `39` status `ready` deltaP `45.3259` edge `0.3747` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9531` n `48` status `ready` deltaP `39.7569` edge `0.1381` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.6088` n `48` status `ready` deltaP `11.9918` edge `0.2239` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4942` n `48` status `ready` deltaP `23.4375` edge `0.2178` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3952` n `48` status `ready` deltaP `29.3699` edge `0.0251` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.012` n `48` status `ready` deltaP `24.6528` edge `0.0405` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.88` n `48` status `ready` deltaP `16.5544` edge `0.0889` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.8483` n `48` status `ready` deltaP `16.7683` edge `0.0645` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.4897` n `39` status `ready` deltaP `19.8132` edge `0.0262` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.141` n `48` status `ready` deltaP `3.4045` edge `0.3891` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.1298` n `39` status `ready` deltaP `19.0627` edge `0.0509` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8516` n `39` status `ready` deltaP `15.2674` edge `0.0038` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
