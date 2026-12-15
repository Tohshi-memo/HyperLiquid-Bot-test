# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T08:52:28.071615+00:00`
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

- `news_risk_high->unknown_4h` score `755.4529` n `39` status `ready` deltaP `2.6736` edge `62.9438` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.3072` n `48` status `ready` deltaP `4.3403` edge `60.33` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.9193` n `48` status `ready` deltaP `10.3659` edge `32.5075` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8981` n `48` status `ready` deltaP `2.9192` edge `13.7291` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.1617` n `48` status `ready` deltaP `38.5417` edge `1.4892` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5644` n `48` status `ready` deltaP `34.2014` edge `1.3404` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.8524` n `48` status `ready` deltaP `25.6944` edge `1.1701` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9398` n `39` status `ready` deltaP `44.6314` edge `0.362` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.1966` n `48` status `ready` deltaP `13.6687` edge `0.2617` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6944` n `48` status `ready` deltaP `36.8056` edge `0.1246` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4782` n `48` status `ready` deltaP `30.437` edge `0.0249` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4626` n `48` status `ready` deltaP `23.2639` edge `0.2149` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0705` n `48` status `ready` deltaP `18.75` edge `0.0698` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `2.0084` n `48` status `ready` deltaP `17.0035` edge `0.0966` maxDD `-2.0741`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.7119` n `39` status `ready` deltaP `21.7949` edge `0.0315` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.511` n `48` status `ready` deltaP `4.624` edge `0.4284` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.011` n `39` status `ready` deltaP `17.8432` edge `0.0438` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9345` n `39` status `ready` deltaP `16.3345` edge `0.0036` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7921` n `48` status `ready` deltaP `4.5732` edge `0.1481` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
