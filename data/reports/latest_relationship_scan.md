# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T11:07:23.972961+00:00`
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

- `news_risk_high->unknown_4h` score `750.5041` n `39` status `ready` deltaP `2.6736` edge `62.5314` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.2847` n `48` status `ready` deltaP `4.5139` edge `60.4103` maxDD `0.0`
- `market_context_high->unknown_4h` score `385.9705` n `48` status `ready` deltaP `10.3659` edge `32.0951` maxDD `0.0`
- `market_context_high->unknown_1h` score `165.6133` n `48` status `ready` deltaP `3.0689` edge `13.7877` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.5241` n `48` status `ready` deltaP `38.5417` edge `1.5194` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4996` n `48` status `ready` deltaP `34.2014` edge `1.3321` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.4253` n `48` status `ready` deltaP `27.0833` edge `1.2343` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9765` n `39` status `ready` deltaP `44.6314` edge `0.3667` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.9828` n `48` status `ready` deltaP `12.6016` edge `0.251` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7006` n `48` status `ready` deltaP `36.8056` edge `0.1254` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4282` n `48` status `ready` deltaP `29.8272` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.3752` n `48` status `ready` deltaP `22.0486` edge `0.2118` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0204` n `48` status `ready` deltaP `24.6528` edge `0.0412` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9649` n `48` status `ready` deltaP `17.8354` edge `0.0671` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.9268` n `48` status `ready` deltaP `16.8538` edge `0.0908` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6063` n `39` status `ready` deltaP `20.8803` edge `0.0288` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.3839` n `48` status `ready` deltaP `3.7094` edge `0.4182` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0865` n `39` status `ready` deltaP `18.6054` edge `0.0484` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8845` n `39` status `ready` deltaP `15.7247` edge `0.0035` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7097` n `48` status `ready` deltaP `3.9634` edge `0.1416` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
