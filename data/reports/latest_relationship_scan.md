# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T20:52:33.105921+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8607`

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

- `news_risk_high->unknown_4h` score `744.7735` n `39` status `ready` deltaP `2.2162` edge `62.0569` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `716.5115` n `48` status `ready` deltaP `4.5139` edge `59.6792` maxDD `0.0`
- `market_context_high->unknown_4h` score `380.2399` n `48` status `ready` deltaP `9.9085` edge `31.6206` maxDD `0.0`
- `market_context_high->unknown_1h` score `169.6307` n `48` status `ready` deltaP `3.9671` edge `14.1165` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5839` n `48` status `ready` deltaP `40.7986` edge `1.676` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.64` n `48` status `ready` deltaP `33.8541` edge `1.6013` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.7744` n `48` status `ready` deltaP `38.5416` edge `1.4666` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1124` n `39` status `ready` deltaP `45.3259` edge `0.3795` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0514` n `48` status `ready` deltaP `40.9722` edge `0.1426` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3989` n `48` status `ready` deltaP `22.743` edge `0.2102` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3148` n `48` status `ready` deltaP `28.4553` edge `0.0245` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2927` n `48` status `ready` deltaP `10.6199` edge `0.2067` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9736` n `48` status `ready` deltaP `24.6528` edge `0.0373` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7026` n `48` status `ready` deltaP `15.6562` edge `0.0801` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.7026` n `48` status `ready` deltaP `15.3963` edge `0.0615` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.344` n `39` status `ready` deltaP `18.4412` edge `0.0232` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1533` n `39` status `ready` deltaP `19.2152` edge `0.0529` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8253` n `48` status `ready` deltaP `1.7277` edge `0.3598` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7712` n `39` status `ready` deltaP `14.3528` edge `0.0032` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
