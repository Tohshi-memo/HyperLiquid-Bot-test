# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T06:07:28.109702+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8553`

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

- `market_context_high->unknown_24h` score `867.4897` n `40` status `ready` deltaP `4.8611` edge `72.2584` maxDD `0.0`
- `news_risk_high->unknown_4h` score `753.8213` n `39` status `ready` deltaP `2.0638` edge `62.8119` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `479.6117` n `40` status `ready` deltaP `9.7561` edge `39.9026` maxDD `0.0`
- `market_context_high->unknown_1h` score `251.3004` n `40` status `ready` deltaP `3.3683` edge `20.9263` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.5787` n `40` status `ready` deltaP `38.2639` edge `1.5258` maxDD `-2.2802`
- `news_risk_high->unknown_24h` score `19.4619` n `39` status `ready` deltaP `-2.8312` edge `1.6504` maxDD `-0.1095`
- `market_context_high->crypto_major_24h` score `12.1838` n `40` status `ready` deltaP `33.0903` edge `1.4197` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.1414` n `40` status `ready` deltaP `40.7986` edge `1.3704` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `4.9597` n `39` status `ready` deltaP `43.5898` edge `0.3715` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2168` n `40` status `ready` deltaP `43.5069` edge `0.1469` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3954` n `40` status `ready` deltaP `21.8413` edge `0.0966` maxDD `-2.0741`
- `market_context_high->fx_4h` score `2.1567` n `40` status `ready` deltaP `27.4085` edge `0.0183` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.034` n `40` status `ready` deltaP `17.2569` edge `0.2` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6059` n `39` status `ready` deltaP `20.5754` edge `0.0308` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.3496` n `40` status `ready` deltaP `18.7805` edge `0.07` maxDD `-0.108`
- `news_risk_high->fx_4h` score `0.9541` n `39` status `ready` deltaP `16.6393` edge `0.0032` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8763` n `39` status `ready` deltaP `15.4042` edge `0.0428` maxDD `-0.3182`
- `market_context_high->commodity_24h` score `0.8456` n `40` status `ready` deltaP `19.1667` edge `0.145` maxDD `-7.8159`
- `market_context_high->fx_24h` score `0.7582` n `40` status `ready` deltaP `17.6389` edge `0.0168` maxDD `-0.3081`
- `market_context_high->fx_1h` score `0.5363` n `40` status `ready` deltaP `13.0988` edge `0.0032` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
