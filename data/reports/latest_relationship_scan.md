# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T08:52:36.103296+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9381`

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

- `market_context_high->unknown_24h` score `880.5976` n `48` status `ready` deltaP `3.125` edge `73.3623` maxDD `0.0`
- `news_risk_high->unknown_4h` score `764.982` n `39` status `ready` deltaP `0.6918` edge `63.7511` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `400.4483` n `48` status `ready` deltaP `8.3841` edge `33.3148` maxDD `0.0`
- `market_context_high->unknown_1h` score `111.1729` n `48` status `ready` deltaP `2.7695` edge `9.253` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.5142` n `48` status `ready` deltaP `26.5625` edge `1.0151` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.336` n `48` status `ready` deltaP `23.6111` edge `0.8689` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.9735` n `48` status `ready` deltaP `19.0972` edge `0.845` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3952` n `48` status `ready` deltaP `29.3699` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1506` n `48` status `ready` deltaP `19.5122` edge `0.0714` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9434` n `48` status `ready` deltaP `23.0902` edge `0.1495` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9136` n `48` status `ready` deltaP `26.2153` edge `0.0951` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.792` n `39` status `ready` deltaP `22.5571` edge `0.0331` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3776` n `48` status `ready` deltaP `14.0095` edge `0.064` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9943` n `39` status `ready` deltaP `16.6237` edge `0.0498` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9661` n `48` status `ready` deltaP `15.1042` edge `0.017` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8516` n `39` status `ready` deltaP `15.2674` edge `0.0038` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8432` n `48` status `ready` deltaP `6.0467` edge `0.1164` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.7405` n `48` status `ready` deltaP `1.1179` edge `0.353` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6517` n `48` status `ready` deltaP `15.1821` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.5765` n `48` status `ready` deltaP `5.2021` edge `0.1071` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
