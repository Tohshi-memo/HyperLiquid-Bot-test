# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T16:37:48.203546+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9023`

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

- `market_context_high->unknown_24h` score `961.9722` n `33` status `ready` deltaP `3.4722` edge `80.1412` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.5942` n `39` status `ready` deltaP `4.9601` edge `72.857` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.4903` n `39` status `ready` deltaP `-4.2201` edge `54.9954` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `278.4008` n `35` status `ready` deltaP `4.081` edge `23.1967` maxDD `-0.907`
- `market_context_high->unknown_1h` score `185.9469` n `38` status `ready` deltaP `5.3183` edge `15.4793` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.7751` n `33` status `ready` deltaP `24.9842` edge `1.1307` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.0151` n `33` status `ready` deltaP `23.0745` edge `0.9257` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.4783` n `33` status `ready` deltaP `21.3068` edge `0.483` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.7386` n `33` status `ready` deltaP `37.1054` edge `0.267` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.6838` n `33` status `ready` deltaP `25.5682` edge `0.1783` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.9237` n `33` status `ready` deltaP `29.5613` edge `0.0711` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.5116` n `39` status `ready` deltaP `29.18` edge `0.1537` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.44` n `38` status `ready` deltaP `26.2291` edge `0.0515` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3074` n `38` status `ready` deltaP `15.7028` edge `0.0267` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.2552` n `35` status `ready` deltaP `16.8205` edge `0.0891` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2068` n `39` status `ready` deltaP `19.0784` edge `0.008` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.0688` n `39` status `ready` deltaP `17.2217` edge `0.0084` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4712` n `39` status `ready` deltaP `10.3737` edge `0.0244` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.292` n `35` status `ready` deltaP `8.2839` edge `0.0124` maxDD `-0.7482`
- `news_risk_high->metal_1h` score `0.2546` n `39` status `ready` deltaP `8.3756` edge `0.0025` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
