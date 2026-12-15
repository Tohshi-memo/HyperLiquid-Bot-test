# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T05:52:27.724285+00:00`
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

- `market_context_high->unknown_24h` score `780.1732` n `48` status `ready` deltaP `4.3403` edge `64.9855` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.2009` n `39` status `ready` deltaP `2.6736` edge `62.6728` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `387.6673` n `48` status `ready` deltaP `10.3659` edge `32.2365` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9341` n `48` status `ready` deltaP `2.9192` edge `13.7321` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `21.693` n `39` status `ready` deltaP `-3.352` edge `1.8398` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `19.2617` n `48` status `ready` deltaP `38.5417` edge `1.4142` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6822` n `48` status `ready` deltaP `34.2014` edge `1.3555` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.9613` n `48` status `ready` deltaP `24.6527` edge `1.0628` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.8028` n `39` status `ready` deltaP `43.2425` edge `0.3537` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.7622` n `48` status `ready` deltaP `11.8394` edge `0.2377` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6881` n `48` status `ready` deltaP `36.8056` edge `0.1238` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6059` n `48` status `ready` deltaP `31.8089` edge `0.0264` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5025` n `48` status `ready` deltaP `23.6111` edge `0.2177` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2888` n `48` status `ready` deltaP `20.5793` edge `0.0758` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.9302` n `39` status `ready` deltaP `23.6242` edge `0.0375` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.8812` n `48` status `ready` deltaP `16.5544` edge `0.089` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `1.202` n `48` status `ready` deltaP `3.5569` edge `0.3959` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0623` n `39` status `ready` deltaP `17.7064` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0088` n `39` status `ready` deltaP `17.9957` edge `0.0425` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
