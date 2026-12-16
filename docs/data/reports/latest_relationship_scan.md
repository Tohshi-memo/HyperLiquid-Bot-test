# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T03:22:37.803793+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `market_context_high->unknown_24h` score `753.2881` n `48` status `ready` deltaP `4.8611` edge `62.7416` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.8305` n `39` status `ready` deltaP `2.0638` edge `62.396` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `384.2969` n `48` status `ready` deltaP `9.7561` edge `31.9597` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.5445` n `48` status `ready` deltaP `3.0689` edge `14.3653` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9655` n `48` status `ready` deltaP `42.0139` edge `1.6997` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `15.1132` n `48` status `ready` deltaP `37.6736` edge `1.7647` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.3027` n `48` status `ready` deltaP `42.8819` edge `1.6336` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0247` n `39` status `ready` deltaP `44.2842` edge `0.3752` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.4085` n `48` status `ready` deltaP `45.1389` edge `0.1606` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4709` n `48` status `ready` deltaP `22.5694` edge `0.2206` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3822` n `48` status `ready` deltaP `29.5223` edge `0.023` maxDD `-0.0372`
- `market_context_high->metal_4h` score `1.9973` n `48` status `ready` deltaP `17.8354` edge `0.0698` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.8534` n `48` status `ready` deltaP `24.3056` edge `0.0296` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `1.8485` n `48` status `ready` deltaP `8.6382` edge `0.1829` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `1.6387` n `39` status `ready` deltaP `20.8803` edge `0.0315` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5167` n `48` status `ready` deltaP `14.758` edge `0.0706` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `0.9722` n `48` status `ready` deltaP `2.0326` edge `0.3766` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9125` n `39` status `ready` deltaP `15.7091` edge `0.0454` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8385` n `39` status `ready` deltaP `15.4198` edge `0.0017` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6003` n `48` status `ready` deltaP `14.2839` edge `0.0035` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
