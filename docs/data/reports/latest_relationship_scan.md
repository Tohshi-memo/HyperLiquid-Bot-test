# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T11:22:29.219690+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `882.9479` n `48` status `ready` deltaP `3.2986` edge `73.557` maxDD `0.0`
- `news_risk_high->unknown_4h` score `724.4604` n `39` status `ready` deltaP `0.6918` edge `60.3743` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `359.9267` n `48` status `ready` deltaP `8.3841` edge `29.938` maxDD `0.0`
- `market_context_high->unknown_1h` score `105.6889` n `48` status `ready` deltaP `2.7695` edge `8.796` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.9255` n `48` status `ready` deltaP `28.2986` edge `1.0378` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.9169` n `48` status `ready` deltaP `25.3472` edge `0.9318` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7645` n `48` status `ready` deltaP `19.0972` edge `0.8182` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.327` n `48` status `ready` deltaP `28.6077` edge `0.0245` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1446` n `48` status `ready` deltaP `19.5122` edge `0.0709` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.991` n `48` status `ready` deltaP `23.0902` edge `0.1556` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9877` n `48` status `ready` deltaP `27.4306` edge `0.0965` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.786` n `39` status `ready` deltaP `22.5571` edge `0.0326` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3117` n `48` status `ready` deltaP `13.7101` edge `0.0605` maxDD `-2.0741`
- `market_context_high->fx_24h` score `0.998` n `48` status `ready` deltaP `15.2778` edge `0.0185` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9425` n `39` status `ready` deltaP `16.1664` edge `0.0462` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.7834` n `39` status `ready` deltaP `14.5052` edge `0.0032` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.6716` n `48` status `ready` deltaP `6.0467` edge `0.1021` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6268` n `48` status `ready` deltaP `14.733` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.5151` n `48` status `ready` deltaP `1.1179` edge `0.3241` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.4994` n `48` status `ready` deltaP `4.4536` edge `0.1022` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
