# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T03:22:27.212824+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `830.7448` n `48` status `ready` deltaP `4.3403` edge `69.1998` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.8473` n `39` status `ready` deltaP `2.3687` edge `62.4787` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.3137` n `48` status `ready` deltaP `10.061` edge `32.0424` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2129` n `48` status `ready` deltaP `2.9192` edge `13.422` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `72.2646` n `39` status `ready` deltaP `-3.352` edge `6.0541` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.5429` n `48` status `ready` deltaP `38.5417` edge `1.3543` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7134` n `48` status `ready` deltaP `34.2014` edge `1.3595` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.439` n `48` status `ready` deltaP `24.4791` edge `0.997` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.633` n `39` status `ready` deltaP `41.5064` edge `0.3435` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6565` n `48` status `ready` deltaP `36.6319` edge `0.1209` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6349` n `48` status `ready` deltaP `31.9613` edge `0.0278` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4924` n `48` status `ready` deltaP `23.6111` edge `0.2164` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.4487` n `48` status `ready` deltaP `10.6199` edge `0.2197` maxDD `-3.5821`
- `market_context_high->metal_4h` score `2.4306` n `48` status `ready` deltaP `21.6463` edge `0.0805` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `2.072` n `39` status `ready` deltaP `24.6912` edge `0.0422` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7122` n `48` status `ready` deltaP `15.5065` edge `0.0819` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0913` n `39` status `ready` deltaP `17.8588` edge `0.0065` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.9605` n `48` status `ready` deltaP `2.0326` edge `0.3751` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9536` n `39` status `ready` deltaP `17.3859` edge `0.0395` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
