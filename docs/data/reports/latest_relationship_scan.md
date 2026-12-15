# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T11:22:35.948093+00:00`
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

- `news_risk_high->unknown_4h` score `749.1361` n `39` status `ready` deltaP `2.6736` edge `62.4174` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `723.6503` n `48` status `ready` deltaP `4.5139` edge `60.2741` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.6025` n `48` status `ready` deltaP `10.3659` edge `31.9811` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.3677` n `48` status `ready` deltaP `3.0689` edge `13.6839` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.5637` n `48` status `ready` deltaP `38.5417` edge `1.5227` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.4996` n `48` status `ready` deltaP `34.2014` edge `1.3321` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.4882` n `48` status `ready` deltaP `27.2569` edge `1.2412` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9765` n `39` status `ready` deltaP `44.6314` edge `0.3667` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.9382` n `48` status `ready` deltaP `12.4492` edge `0.2483` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7022` n `48` status `ready` deltaP `36.8056` edge `0.1256` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4148` n `48` status `ready` deltaP `29.6748` edge `0.0247` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.3654` n `48` status `ready` deltaP `21.875` edge `0.2117` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0216` n `48` status `ready` deltaP `24.6528` edge `0.0413` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9661` n `48` status `ready` deltaP `17.8354` edge `0.0672` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.9268` n `48` status `ready` deltaP `16.8538` edge `0.0908` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6075` n `39` status `ready` deltaP `20.8803` edge `0.0289` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.3408` n `48` status `ready` deltaP `3.5569` edge `0.4137` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.088` n `39` status `ready` deltaP `18.6054` edge `0.0486` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8711` n `39` status `ready` deltaP `15.5723` edge `0.0034` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7019` n `48` status `ready` deltaP `3.9634` edge `0.1406` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
