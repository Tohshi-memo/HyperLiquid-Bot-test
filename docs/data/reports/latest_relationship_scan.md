# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T07:52:24.665350+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8868`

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

- `news_risk_high->unknown_4h` score `755.3605` n `39` status `ready` deltaP `2.6736` edge `62.9361` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `738.9772` n `48` status `ready` deltaP `4.3403` edge `61.5525` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.8269` n `48` status `ready` deltaP `10.3659` edge `32.4998` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8285` n `48` status `ready` deltaP `2.9192` edge `13.7233` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.8461` n `48` status `ready` deltaP `38.5417` edge `1.4629` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5893` n `48` status `ready` deltaP `34.2014` edge `1.3436` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.505` n `48` status `ready` deltaP `25.0` edge `1.1302` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.925` n `39` status `ready` deltaP `44.6314` edge `0.3601` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.0434` n `48` status `ready` deltaP `13.0589` edge `0.253` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6905` n `48` status `ready` deltaP `36.8056` edge `0.1241` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.533` n `48` status `ready` deltaP `31.0467` edge `0.0254` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4885` n `48` status `ready` deltaP `23.6111` edge `0.2159` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1396` n `48` status `ready` deltaP `19.3598` edge `0.0715` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9316` n `48` status `ready` deltaP `16.7041` edge `0.0922` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.781` n `39` status `ready` deltaP `22.4047` edge `0.0332` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.3927` n `48` status `ready` deltaP `4.0143` edge `0.4173` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0212` n `39` status `ready` deltaP `17.9957` edge `0.0441` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9893` n `39` status `ready` deltaP `16.9442` edge `0.0041` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.8589` n `48` status `ready` deltaP `5.1829` edge `0.1526` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
