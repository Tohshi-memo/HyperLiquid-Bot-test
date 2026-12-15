# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T10:22:28.981629+00:00`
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

- `news_risk_high->unknown_4h` score `750.4513` n `39` status `ready` deltaP `2.6736` edge `62.527` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.1328` n `48` status `ready` deltaP `4.3403` edge `60.3988` maxDD `0.0`
- `market_context_high->unknown_4h` score `385.9177` n `48` status `ready` deltaP `10.3659` edge `32.0907` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8225` n `48` status `ready` deltaP `3.0689` edge `13.7218` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.3909` n `48` status `ready` deltaP `38.5417` edge `1.5083` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5145` n `48` status `ready` deltaP `34.2014` edge `1.334` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `10.222` n `48` status `ready` deltaP `26.5625` edge `1.2117` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9648` n `39` status `ready` deltaP `44.6314` edge `0.3652` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.0854` n `48` status `ready` deltaP `13.0589` edge `0.2565` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6983` n `48` status `ready` deltaP `36.8056` edge `0.1251` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4282` n `48` status `ready` deltaP `29.8272` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4101` n `48` status `ready` deltaP `22.5694` edge `0.2128` maxDD `-1.6753`
- `market_context_high->fx_24h` score `2.0156` n `48` status `ready` deltaP `24.6528` edge `0.0408` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9941` n `48` status `ready` deltaP `18.1402` edge `0.0675` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.8908` n `48` status `ready` deltaP `16.5544` edge `0.0898` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6355` n `39` status `ready` deltaP `21.1851` edge `0.0292` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4669` n `48` status `ready` deltaP `4.1667` edge `0.4258` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0779` n `39` status `ready` deltaP `18.6054` edge `0.0473` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8845` n `39` status `ready` deltaP `15.7247` edge `0.0035` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.7175` n `48` status `ready` deltaP `3.9634` edge `0.1426` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
