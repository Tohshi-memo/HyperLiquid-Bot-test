# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T21:52:26.477027+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10639`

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

- `news_risk_high->unknown_4h` score `736.2065` n `38` status `ready` deltaP `-1.4923` edge `61.3677` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `521.6832` n `52` status `ready` deltaP `2.4306` edge `43.4574` maxDD `0.0`
- `market_context_high->unknown_4h` score `199.5117` n `57` status `ready` deltaP `4.648` edge `16.6055` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `58.3486` n `57` status `ready` deltaP `3.845` edge `4.8438` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.7788` n `52` status `ready` deltaP `30.5556` edge `1.1112` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.0139` n `52` status `ready` deltaP `30.836` edge `0.9883` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.1772` n `52` status `ready` deltaP `15.9455` edge `0.6551` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.0651` n `52` status `ready` deltaP `21.1271` edge `0.1616` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7121` n `57` status `ready` deltaP `11.7832` edge `0.2339` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.4989` n `52` status `ready` deltaP `22.7965` edge `0.095` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.858` n `57` status `ready` deltaP `5.988` edge `0.4638` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.8476` n `38` status `ready` deltaP `23.8366` edge `0.0292` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.7802` n `57` status `ready` deltaP `16.8191` edge `0.061` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5185` n `57` status `ready` deltaP `20.9403` edge `0.0181` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4867` n `57` status `ready` deltaP `12.6431` edge `0.0822` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1484` n `52` status `ready` deltaP `24.3323` edge `0.0222` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.0556` n `38` status `ready` deltaP `17.3059` edge `0.0531` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6349` n `57` status `ready` deltaP `3.5955` edge `0.1253` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5678` n `38` status `ready` deltaP `15.6772` edge `0.0029` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4572` n `57` status `ready` deltaP `14.3739` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
