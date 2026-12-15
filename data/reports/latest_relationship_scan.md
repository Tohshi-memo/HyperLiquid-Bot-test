# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T10:07:29.438783+00:00`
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

- `news_risk_high->unknown_4h` score `750.4585` n `39` status `ready` deltaP `2.6736` edge `62.5276` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.1292` n `48` status `ready` deltaP `4.3403` edge `60.3985` maxDD `0.0`
- `market_context_high->unknown_4h` score `385.9249` n `48` status `ready` deltaP `10.3659` edge `32.0913` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.7757` n `48` status `ready` deltaP `3.0689` edge `13.7179` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.3573` n `48` status `ready` deltaP `38.5417` edge `1.5055` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.523` n `48` status `ready` deltaP `34.2014` edge `1.3351` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.1607` n `48` status `ready` deltaP `26.3889` edge `1.205` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9585` n `39` status `ready` deltaP `44.6314` edge `0.3644` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.1144` n `48` status `ready` deltaP `13.2113` edge `0.2579` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6975` n `48` status `ready` deltaP `36.8056` edge `0.125` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4404` n `48` status `ready` deltaP `29.9796` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.423` n `48` status `ready` deltaP `22.743` edge `0.2133` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0144` n `48` status `ready` deltaP `24.6528` edge `0.0407` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.0111` n `48` status `ready` deltaP `18.2927` edge `0.0679` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.8908` n `48` status `ready` deltaP `16.5544` edge `0.0898` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6525` n `39` status `ready` deltaP `21.3376` edge `0.0296` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4842` n `48` status `ready` deltaP `4.3191` edge `0.427` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0645` n `39` status `ready` deltaP `18.453` edge `0.0466` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8967` n `39` status `ready` deltaP `15.8771` edge `0.0035` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7214` n `48` status `ready` deltaP `3.9634` edge `0.1431` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
