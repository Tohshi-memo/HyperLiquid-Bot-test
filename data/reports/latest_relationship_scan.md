# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T02:37:33.026387+00:00`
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

- `market_context_high->unknown_24h` score `846.5404` n `48` status `ready` deltaP `4.3403` edge `70.5161` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.8087` n `39` status `ready` deltaP `2.2162` edge `62.4765` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.2751` n `48` status `ready` deltaP `9.9085` edge `32.0402` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2536` n `48` status `ready` deltaP `3.2186` edge `13.4234` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `88.0602` n `39` status `ready` deltaP `-3.352` edge `7.3704` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.3149` n `48` status `ready` deltaP `38.5417` edge `1.3353` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.704` n `48` status `ready` deltaP `34.2014` edge `1.3583` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.2911` n `48` status `ready` deltaP `24.3055` edge `0.9792` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.5802` n `39` status `ready` deltaP `40.9856` edge `0.3402` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6495` n `48` status `ready` deltaP `36.6319` edge `0.12` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6373` n `48` status `ready` deltaP `31.9613` edge `0.028` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4924` n `48` status `ready` deltaP `23.6111` edge `0.2164` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.4572` n `48` status `ready` deltaP `21.7988` edge `0.0817` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `2.3317` n `48` status `ready` deltaP `10.1626` edge `0.213` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `2.0986` n `39` status `ready` deltaP `24.8437` edge `0.0434` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7134` n `48` status `ready` deltaP `15.5065` edge `0.082` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0937` n `39` status `ready` deltaP `17.8588` edge `0.0067` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.9236` n `39` status `ready` deltaP `16.9286` edge `0.0387` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9175` n `48` status `ready` deltaP `1.8801` edge `0.3706` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
