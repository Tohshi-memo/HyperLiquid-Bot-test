# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T06:52:31.322375+00:00`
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

- `market_context_high->unknown_24h` score `758.56` n `48` status `ready` deltaP `4.3403` edge `63.1844` maxDD `0.0`
- `news_risk_high->unknown_4h` score `753.8137` n `39` status `ready` deltaP `2.6736` edge `62.8072` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `389.2801` n `48` status `ready` deltaP `10.3659` edge `32.3709` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9461` n `48` status `ready` deltaP `2.9192` edge `13.7331` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.5377` n `48` status `ready` deltaP `38.5417` edge `1.4372` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6291` n `48` status `ready` deltaP `34.2014` edge `1.3487` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.1937` n `48` status `ready` deltaP `24.6527` edge `1.0926` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.8655` n `39` status `ready` deltaP `43.937` edge `0.3571` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.8842` n `48` status `ready` deltaP `12.4492` edge `0.2438` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6889` n `48` status `ready` deltaP `36.8056` edge `0.1239` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5597` n `48` status `ready` deltaP `31.3516` edge `0.0256` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4963` n `48` status `ready` deltaP `23.6111` edge `0.2169` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2148` n `48` status `ready` deltaP `19.9695` edge `0.0737` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0072` n `48` status `ready` deltaP `24.6528` edge `0.0401` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9232` n `48` status `ready` deltaP `16.7041` edge `0.0915` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.8562` n `39` status `ready` deltaP `23.0144` edge `0.0354` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.2698` n `48` status `ready` deltaP `3.5569` edge `0.4046` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0161` n `39` status `ready` deltaP `17.2491` edge `0.0043` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0103` n `39` status `ready` deltaP `17.9957` edge `0.0427` maxDD `-0.3182`
- `market_context_high->equity_4h` score `0.9273` n `48` status `ready` deltaP `5.7927` edge `0.1573` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
