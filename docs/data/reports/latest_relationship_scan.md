# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T01:52:29.501217+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `862.3307` n `48` status `ready` deltaP `4.5139` edge `71.8308` maxDD `0.0`
- `news_risk_high->unknown_4h` score `754.6937` n `39` status `ready` deltaP `2.0638` edge `62.8846` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `390.1601` n `48` status `ready` deltaP `9.7561` edge `32.4483` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2872` n `48` status `ready` deltaP `3.2186` edge `13.4262` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `103.8505` n `39` status `ready` deltaP `-3.1784` edge `8.6851` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.0099` n `48` status `ready` deltaP `38.1944` edge `1.3122` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6295` n `48` status `ready` deltaP `34.0277` edge `1.3499` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.0948` n `48` status `ready` deltaP `23.7847` edge `0.9575` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.5266` n `39` status `ready` deltaP `40.4648` edge `0.3368` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6361` n `48` status `ready` deltaP `31.9613` edge `0.0279` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.6091` n `48` status `ready` deltaP `36.1111` edge `0.1183` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4846` n `48` status `ready` deltaP `23.6111` edge `0.2154` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.473` n `48` status `ready` deltaP `21.9512` edge `0.082` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `2.1511` n `48` status `ready` deltaP `9.7053` edge `0.201` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `2.1144` n `39` status `ready` deltaP `24.9961` edge `0.0437` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.9988` n `48` status `ready` deltaP `24.6528` edge `0.0394` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6918` n `48` status `ready` deltaP `15.3568` edge `0.0812` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0925` n `39` status `ready` deltaP `17.8588` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8952` n `39` status `ready` deltaP `16.4713` edge `0.0381` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.811` n `48` status `ready` deltaP `1.4228` edge `0.36` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
