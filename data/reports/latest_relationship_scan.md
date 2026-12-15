# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T17:52:32.209585+00:00`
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

- `news_risk_high->unknown_4h` score `745.2179` n `39` status `ready` deltaP `2.5211` edge `62.0919` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `723.3467` n `48` status `ready` deltaP `4.5139` edge `60.2488` maxDD `0.0`
- `market_context_high->unknown_4h` score `380.6843` n `48` status `ready` deltaP `10.2134` edge `31.6556` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.152` n `48` status `ready` deltaP `3.6677` edge `13.8286` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.354` n `48` status `ready` deltaP `40.625` edge `1.658` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.9639` n `48` status `ready` deltaP `31.7708` edge `1.5285` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.3585` n `48` status `ready` deltaP `36.6319` edge `1.426` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0719` n `39` status `ready` deltaP `45.3259` edge `0.3743` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9418` n `48` status `ready` deltaP `39.5833` edge `0.1378` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.61` n `48` status `ready` deltaP `11.9918` edge `0.224` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4981` n `48` status `ready` deltaP `23.4375` edge `0.2183` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4074` n `48` status `ready` deltaP `29.5223` edge `0.0251` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.0156` n `48` status `ready` deltaP `24.6528` edge `0.0408` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.8896` n `48` status `ready` deltaP `16.5544` edge `0.0897` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.8689` n `48` status `ready` deltaP `16.9207` edge `0.0652` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.5103` n `39` status `ready` deltaP `19.9656` edge `0.0269` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.1441` n `48` status `ready` deltaP `3.4045` edge `0.3895` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.1259` n `39` status `ready` deltaP `19.0627` edge `0.0504` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8637` n `39` status `ready` deltaP `15.4198` edge `0.0038` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6275` n `48` status `ready` deltaP `14.733` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
