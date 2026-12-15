# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T09:22:37.211608+00:00`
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

- `news_risk_high->unknown_4h` score `755.4865` n `39` status `ready` deltaP `2.6736` edge `62.9466` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.2304` n `48` status `ready` deltaP `4.3403` edge `60.3236` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.9529` n `48` status `ready` deltaP `10.3659` edge `32.5103` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8033` n `48` status `ready` deltaP `2.9192` edge `13.7212` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.2553` n `48` status `ready` deltaP `38.5417` edge `1.497` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5488` n `48` status `ready` deltaP `34.2014` edge `1.3384` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.9905` n `48` status `ready` deltaP `26.0416` edge `1.1855` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9484` n `39` status `ready` deltaP `44.6314` edge `0.3631` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.199` n `48` status `ready` deltaP `13.6687` edge `0.2619` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6952` n `48` status `ready` deltaP `36.8056` edge `0.1247` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4782` n `48` status `ready` deltaP `30.437` edge `0.0249` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4504` n `48` status `ready` deltaP `23.0902` edge `0.2145` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0499` n `48` status `ready` deltaP `18.5976` edge `0.0691` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9712` n `48` status `ready` deltaP `17.0035` edge `0.0935` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6913` n `39` status `ready` deltaP `21.6425` edge `0.0308` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.518` n `48` status `ready` deltaP `4.624` edge `0.4293` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0259` n `39` status `ready` deltaP `17.9957` edge `0.0447` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9345` n `39` status `ready` deltaP `16.3345` edge `0.0036` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7622` n `48` status `ready` deltaP `4.2683` edge `0.1463` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
