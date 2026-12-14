# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T05:07:27.197726+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10718`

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

- `news_risk_high->unknown_4h` score `718.3822` n `39` status `ready` deltaP `-0.3752` edge `59.8749` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `538.6228` n `43` status `ready` deltaP `3.125` edge `44.8644` maxDD `0.0`
- `market_context_high->unknown_4h` score `353.8486` n `48` status `ready` deltaP `7.3171` edge `29.4386` maxDD `0.0`
- `market_context_high->unknown_1h` score `93.4478` n `48` status `ready` deltaP `2.3204` edge `7.7789` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `16.0207` n `43` status `ready` deltaP `33.406` edge `1.1384` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `14.9097` n `43` status `ready` deltaP `28.0604` edge `1.0791` maxDD `-0.5621`
- `market_context_high->equity_24h` score `14.6375` n `43` status `ready` deltaP `31.4236` edge `1.0103` maxDD `0.0`
- `market_context_high->metal_24h` score `4.1336` n `43` status `ready` deltaP `31.1531` edge `0.1838` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.954` n `43` status `ready` deltaP `33.9591` edge `0.1075` maxDD `-0.0179`
- `market_context_high->fx_4h` score `2.3842` n `48` status `ready` deltaP `29.2174` edge `0.0252` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.0463` n `48` status `ready` deltaP `18.5976` edge `0.0688` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6877` n `39` status `ready` deltaP `21.6425` edge `0.0305` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2613` n `48` status `ready` deltaP `13.5604` edge `0.0573` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.1148` n `39` status `ready` deltaP `17.9957` edge `0.0561` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9109` n `43` status `ready` deltaP `20.4255` edge `0.0178` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8602` n `48` status `ready` deltaP `6.1992` edge `0.1168` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.8406` n `39` status `ready` deltaP `15.1149` edge `0.0039` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.74` n `48` status `ready` deltaP `1.4228` edge `0.3509` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6112` n `48` status `ready` deltaP `14.4336` edge `0.0039` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4767` n `48` status `ready` deltaP `4.4536` edge `0.0993` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
