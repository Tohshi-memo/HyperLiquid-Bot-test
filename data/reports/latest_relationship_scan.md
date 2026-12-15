# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T09:52:25.300691+00:00`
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

- `news_risk_high->unknown_4h` score `755.4085` n `39` status `ready` deltaP `2.6736` edge `62.9401` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.162` n `48` status `ready` deltaP `4.3403` edge `60.3179` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.8749` n `48` status `ready` deltaP `10.3659` edge `32.5038` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.7517` n `48` status `ready` deltaP `3.0689` edge `13.7159` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.3237` n `48` status `ready` deltaP `38.5417` edge `1.5027` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5293` n `48` status `ready` deltaP `34.2014` edge `1.3359` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.101` n `48` status `ready` deltaP `26.2152` edge `1.1985` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9546` n `39` status `ready` deltaP `44.6314` edge `0.3639` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.1422` n `48` status `ready` deltaP `13.3638` edge `0.2592` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6967` n `48` status `ready` deltaP `36.8056` edge `0.1249` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4526` n `48` status `ready` deltaP `30.1321` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4352` n `48` status `ready` deltaP `22.9166` edge `0.2137` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0281` n `48` status `ready` deltaP `18.4451` edge `0.0683` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.012` n `48` status `ready` deltaP `24.6528` edge `0.0405` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9112` n `48` status `ready` deltaP `16.7041` edge `0.0905` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6695` n `39` status `ready` deltaP `21.49` edge `0.03` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4889` n `48` status `ready` deltaP `4.3191` edge `0.4276` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0519` n `39` status `ready` deltaP `18.3005` edge `0.046` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9089` n `39` status `ready` deltaP `16.0296` edge `0.0035` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7276` n `48` status `ready` deltaP `3.9634` edge `0.1439` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
