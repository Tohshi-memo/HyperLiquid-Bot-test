# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T02:37:25.359740+00:00`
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

- `news_risk_high->unknown_4h` score `748.9709` n `39` status `ready` deltaP `2.0638` edge `62.4077` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `746.6005` n `48` status `ready` deltaP `4.8611` edge `62.1843` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.4373` n `48` status `ready` deltaP `9.7561` edge `31.9714` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.464` n `48` status `ready` deltaP `3.3683` edge `14.3566` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9703` n `48` status `ready` deltaP `42.0139` edge `1.7001` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.9871` n `48` status `ready` deltaP `37.5` edge `1.7497` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.1848` n `48` status `ready` deltaP `42.5347` edge `1.6208` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0666` n `39` status `ready` deltaP `44.805` edge `0.3771` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3744` n `48` status `ready` deltaP `44.6181` edge `0.1597` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4572` n `48` status `ready` deltaP `22.3958` edge `0.22` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.387` n `48` status `ready` deltaP `29.5223` edge `0.0234` maxDD `-0.0372`
- `market_context_high->metal_4h` score `1.9791` n `48` status `ready` deltaP `17.6829` edge `0.0693` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `1.9439` n `48` status `ready` deltaP `9.0955` edge `0.1878` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.863` n `48` status `ready` deltaP `24.3056` edge `0.0304` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6205` n `39` status `ready` deltaP `20.7278` edge `0.031` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5803` n `48` status `ready` deltaP `15.0574` edge `0.0739` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9456` n `39` status `ready` deltaP `16.1664` edge `0.0466` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9431` n `48` status `ready` deltaP `1.7277` edge `0.3749` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8433` n `39` status `ready` deltaP `15.4198` edge `0.0021` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.6438` n `48` status `ready` deltaP `3.5061` edge `0.1362` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
