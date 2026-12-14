# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T07:37:27.331686+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11561`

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

- `market_context_high->unknown_24h` score `949.3684` n `48` status `ready` deltaP `3.125` edge `79.0932` maxDD `0.0`
- `news_risk_high->unknown_4h` score `744.651` n `39` status `ready` deltaP `0.2345` edge `62.0599` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `380.1173` n `48` status `ready` deltaP `7.9268` edge `31.6236` maxDD `0.0`
- `market_context_high->unknown_1h` score `107.825` n `48` status `ready` deltaP `2.3204` edge `8.977` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.3475` n `48` status `ready` deltaP `25.6944` edge `1.007` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.0648` n `48` status `ready` deltaP `19.0972` edge `0.8567` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.0366` n `48` status `ready` deltaP `22.743` edge `0.8363` maxDD `-5.197`
- `market_context_high->fx_4h` score `2.3428` n `48` status `ready` deltaP `28.7601` edge `0.0248` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.153` n `48` status `ready` deltaP `19.5122` edge `0.0716` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9208` n `48` status `ready` deltaP `23.0902` edge `0.1466` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.8645` n `48` status `ready` deltaP `25.3472` edge `0.0946` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7944` n `39` status `ready` deltaP `22.5571` edge `0.0333` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2613` n `48` status `ready` deltaP `13.4107` edge `0.0583` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0163` n `39` status `ready` deltaP `16.7762` edge `0.0516` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.8938` n `48` status `ready` deltaP `14.4098` edge `0.0156` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8684` n `48` status `ready` deltaP `6.0467` edge `0.1185` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.808` n `48` status `ready` deltaP `1.5752` edge `0.3586` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7992` n `39` status `ready` deltaP `14.6576` edge `0.0035` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4783` n `48` status `ready` deltaP `4.4536` edge `0.0995` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
