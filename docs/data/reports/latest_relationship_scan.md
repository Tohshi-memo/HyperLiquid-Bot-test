# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T06:37:53.198596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10709`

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

- `market_context_high->unknown_24h` score `1001.1148` n `48` status `ready` deltaP `3.125` edge `83.4054` maxDD `0.0`
- `news_risk_high->unknown_4h` score `728.9368` n `39` status `ready` deltaP `0.0821` edge `60.7514` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `364.4032` n `48` status `ready` deltaP `7.7744` edge `30.3151` maxDD `0.0`
- `market_context_high->unknown_1h` score `95.8418` n `48` status `ready` deltaP `2.1707` edge `7.9794` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.202` n `48` status `ready` deltaP `25.0` edge `0.9995` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1327` n `48` status `ready` deltaP `19.0972` edge `0.8654` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.7821` n `48` status `ready` deltaP `22.0486` edge `0.8083` maxDD `-5.197`
- `market_context_high->fx_4h` score `2.3562` n `48` status `ready` deltaP `28.9126` edge `0.0249` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1408` n `48` status `ready` deltaP `19.3598` edge `0.0716` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9091` n `48` status `ready` deltaP `23.0902` edge `0.1451` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.8222` n `48` status `ready` deltaP `24.6528` edge `0.0938` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7822` n `39` status `ready` deltaP `22.4047` edge `0.0333` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2434` n `48` status `ready` deltaP `13.261` edge `0.0578` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0446` n `39` status `ready` deltaP `17.081` edge `0.0532` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.9132` n `48` status `ready` deltaP `6.3516` edge `0.1202` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.8395` n `48` status `ready` deltaP `1.8801` edge `0.3606` maxDD `-13.5743`
- `market_context_high->fx_24h` score `0.825` n `48` status `ready` deltaP `13.7153` edge `0.0145` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8126` n `39` status `ready` deltaP `14.8101` edge `0.0036` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4806` n `48` status `ready` deltaP `4.4536` edge `0.0998` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
