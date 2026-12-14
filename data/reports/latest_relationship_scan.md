# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T11:37:26.486785+00:00`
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

- `market_context_high->unknown_24h` score `886.1483` n `48` status `ready` deltaP `3.2986` edge `73.8237` maxDD `0.0`
- `news_risk_high->unknown_4h` score `723.5772` n `39` status `ready` deltaP `0.6918` edge `60.3007` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `359.0435` n `48` status `ready` deltaP `8.3841` edge `29.8644` maxDD `0.0`
- `market_context_high->unknown_1h` score `107.9929` n `48` status `ready` deltaP `2.7695` edge `8.988` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.9765` n `48` status `ready` deltaP `28.4722` edge `1.0409` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.9751` n `48` status `ready` deltaP `25.5208` edge `0.9381` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.752` n `48` status `ready` deltaP `19.0972` edge `0.8166` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3136` n `48` status `ready` deltaP `28.4553` edge `0.0244` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1458` n `48` status `ready` deltaP `19.5122` edge `0.071` maxDD `-0.1143`
- `market_context_high->index_24h` score `1.9975` n `48` status `ready` deltaP `27.6042` edge `0.0966` maxDD `-0.2963`
- `market_context_high->metal_24h` score `1.9957` n `48` status `ready` deltaP `23.0902` edge `0.1562` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7872` n `39` status `ready` deltaP `22.5571` edge `0.0327` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2925` n `48` status `ready` deltaP `13.5604` edge `0.0599` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.0004` n `48` status `ready` deltaP `15.2778` edge `0.0187` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9307` n `39` status `ready` deltaP `16.014` edge `0.0457` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.77` n `39` status `ready` deltaP `14.3528` edge `0.0031` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.6704` n `48` status `ready` deltaP `6.0467` edge `0.102` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.5073` n `48` status `ready` deltaP `1.1179` edge `0.3231` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.4822` n `48` status `ready` deltaP `4.3039` edge `0.101` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
