# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T07:07:30.746209+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8505`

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

- `news_risk_high->unknown_4h` score `760.7585` n `39` status `ready` deltaP `2.0638` edge `63.39` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `626.2609` n `36` status `ready` deltaP `4.8611` edge `52.156` maxDD `0.0`
- `market_context_high->unknown_4h` score `472.7117` n `36` status `ready` deltaP `9.7561` edge `39.3276` maxDD `0.0`
- `market_context_high->unknown_1h` score `239.9683` n `36` status `ready` deltaP `4.6075` edge `19.9737` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `49.0671` n `39` status `ready` deltaP `-2.8312` edge `4.1175` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.5787` n `36` status `ready` deltaP `35.7639` edge `1.3758` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.8017` n `36` status `ready` deltaP `39.4097` edge `1.2079` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.1927` n `36` status `ready` deltaP `30.0347` edge `1.1848` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9551` n `39` status `ready` deltaP `43.5898` edge `0.3709` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0976` n `36` status `ready` deltaP `42.5347` edge `0.1381` maxDD `-0.2963`
- `market_context_high->fx_4h` score `1.9809` n `36` status `ready` deltaP `25.7961` edge `0.0144` maxDD `-0.0372`
- `market_context_high->metal_24h` score `1.7579` n `36` status `ready` deltaP `14.0625` edge `0.1859` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6399` n `39` status `ready` deltaP `20.8803` edge `0.0316` maxDD `-0.0649`
- `market_context_high->commodity_24h` score `1.5182` n `36` status `ready` deltaP `25.0` edge `0.1613` maxDD `-6.6663`
- `market_context_high->crypto_alt_1h` score `1.1985` n `36` status `ready` deltaP `21.4571` edge `0.0532` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.0993` n `36` status `ready` deltaP `15.7521` edge `0.0581` maxDD `-0.108`
- `news_risk_high->fx_4h` score `1.0113` n `39` status `ready` deltaP `17.2491` edge `0.0039` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8701` n `39` status `ready` deltaP `15.4042` edge `0.042` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.7221` n `36` status `ready` deltaP `13.1945` edge `0.0094` maxDD `-0.3081`
- `news_risk_high->metal_1h` score `0.4345` n `39` status `ready` deltaP `11.0702` edge `0.0076` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
