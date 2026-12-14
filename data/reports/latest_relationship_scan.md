# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T18:37:43.986510+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9232`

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

- `market_context_high->unknown_24h` score `910.5764` n `48` status `ready` deltaP `3.8194` edge `75.8559` maxDD `0.0`
- `news_risk_high->unknown_4h` score `760.4359` n `39` status `ready` deltaP `2.2162` edge `63.3621` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `395.9023` n `48` status `ready` deltaP `9.9085` edge `32.9258` maxDD `0.0`
- `market_context_high->unknown_1h` score `163.1077` n `48` status `ready` deltaP `3.0689` edge `13.5789` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `152.0961` n `39` status `ready` deltaP `-3.8729` edge `12.7102` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.5515` n `48` status `ready` deltaP `33.1597` edge `1.1409` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.8568` n `48` status `ready` deltaP `28.993` edge `1.1562` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7589` n `48` status `ready` deltaP `19.9652` edge `0.8117` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1547` n `39` status `ready` deltaP `36.2981` edge `0.3169` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5777` n `48` status `ready` deltaP `31.3516` edge `0.0271` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2249` n `48` status `ready` deltaP `31.0764` edge `0.1026` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2217` n `48` status `ready` deltaP `23.6111` edge `0.1817` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.161` n `48` status `ready` deltaP `19.2073` edge `0.0743` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.8024` n `39` status `ready` deltaP `22.2522` edge `0.036` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.4913` n `48` status `ready` deltaP `20.1389` edge `0.0272` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.428` n `48` status `ready` deltaP `14.3089` edge `0.0662` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.0896` n `48` status `ready` deltaP `7.2662` edge `0.1288` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0341` n `39` status `ready` deltaP `17.2491` edge `0.0058` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8351` n `39` status `ready` deltaP `15.5566` edge `0.0365` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7194` n `48` status `ready` deltaP `16.3797` edge `0.0048` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
