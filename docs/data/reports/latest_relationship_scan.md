# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T11:07:28.369559+00:00`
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

- `market_context_high->unknown_24h` score `882.6892` n `48` status `ready` deltaP `3.125` edge `73.5366` maxDD `0.0`
- `news_risk_high->unknown_4h` score `731.502` n `39` status `ready` deltaP `0.6918` edge `60.9611` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `366.9683` n `48` status `ready` deltaP `8.3841` edge `30.5248` maxDD `0.0`
- `market_context_high->unknown_1h` score `105.6673` n `48` status `ready` deltaP `2.6198` edge `8.7952` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.8732` n `48` status `ready` deltaP `28.125` edge `1.0346` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.8595` n `48` status `ready` deltaP `25.1736` edge `0.9256` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7832` n `48` status `ready` deltaP `19.0972` edge `0.8206` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3404` n `48` status `ready` deltaP `28.7601` edge `0.0246` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1422` n `48` status `ready` deltaP `19.5122` edge `0.0707` maxDD `-0.1143`
- `market_context_high->index_24h` score `1.9869` n `48` status `ready` deltaP `27.4306` edge `0.0964` maxDD `-0.2963`
- `market_context_high->metal_24h` score `1.9863` n `48` status `ready` deltaP `23.0902` edge `0.155` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.7836` n `39` status `ready` deltaP `22.5571` edge `0.0324` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3153` n `48` status `ready` deltaP `13.7101` edge `0.0608` maxDD `-2.0741`
- `market_context_high->fx_24h` score `0.9956` n `48` status `ready` deltaP `15.2778` edge `0.0183` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9543` n `39` status `ready` deltaP `16.3188` edge `0.0467` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.7968` n `39` status `ready` deltaP `14.6576` edge `0.0033` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.686` n `48` status `ready` deltaP `6.0467` edge `0.1033` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.619` n `48` status `ready` deltaP `14.5833` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.537` n `48` status `ready` deltaP `1.1179` edge `0.3269` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.5134` n `48` status `ready` deltaP `4.6033` edge `0.103` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
