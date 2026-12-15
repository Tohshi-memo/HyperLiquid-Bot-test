# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T22:37:26.694049+00:00`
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

- `news_risk_high->unknown_4h` score `747.9197` n `39` status `ready` deltaP `2.0638` edge `62.3201` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `713.0538` n `48` status `ready` deltaP `4.6875` edge `59.3899` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.3861` n `48` status `ready` deltaP `9.7561` edge `31.8838` maxDD `0.0`
- `market_context_high->unknown_1h` score `171.1728` n `48` status `ready` deltaP `3.6677` edge `14.247` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.7834` n `48` status `ready` deltaP `41.4931` edge `1.688` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.0714` n `48` status `ready` deltaP `35.0694` edge `1.6485` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.1528` n `48` status `ready` deltaP `39.7569` edge `1.507` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1179` n `39` status `ready` deltaP `45.3259` edge `0.3802` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1529` n `48` status `ready` deltaP `42.1875` edge `0.1475` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4262` n `48` status `ready` deltaP `22.743` edge `0.2137` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4062` n `48` status `ready` deltaP `29.5223` edge `0.025` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.1177` n `48` status `ready` deltaP `9.8577` edge `0.1972` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9568` n `48` status `ready` deltaP `24.6528` edge `0.0359` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7254` n `48` status `ready` deltaP `15.8059` edge `0.081` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.7136` n `48` status `ready` deltaP `15.5488` edge `0.0614` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.355` n `39` status `ready` deltaP `18.5937` edge `0.0231` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0806` n `39` status `ready` deltaP `18.1481` edge `0.0507` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8625` n `39` status `ready` deltaP `15.4198` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7658` n `48` status `ready` deltaP `1.4228` edge `0.3542` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6205` n `48` status `ready` deltaP `14.5833` edge `0.0041` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
