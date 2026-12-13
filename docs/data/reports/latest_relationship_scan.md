# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T22:52:24.093284+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10671`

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

- `news_risk_high->unknown_4h` score `713.4817` n `39` status `ready` deltaP `-1.1374` edge `59.4716` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `526.1952` n `52` status `ready` deltaP `2.4306` edge `43.8334` maxDD `0.0`
- `market_context_high->unknown_4h` score `210.8411` n `57` status `ready` deltaP `4.8005` edge `17.5486` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `61.5681` n `57` status `ready` deltaP `3.9947` edge `5.1111` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6789` n `52` status `ready` deltaP `29.8611` edge `1.1075` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.1558` n `52` status `ready` deltaP `31.5304` edge `0.9955` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.01` n `52` status `ready` deltaP `15.251` edge `0.6458` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.0122` n `52` status `ready` deltaP `20.7799` edge `0.1595` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7869` n `57` status `ready` deltaP `12.0881` edge `0.2381` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.4182` n `52` status `ready` deltaP `22.102` edge `0.0929` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.8793` n `57` status `ready` deltaP `6.2928` edge `0.4645` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7754` n `57` status `ready` deltaP `16.8191` edge `0.0606` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6856` n `39` status `ready` deltaP `21.9473` edge `0.0283` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4807` n `57` status `ready` deltaP `12.6431` edge `0.0817` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4637` n `57` status `ready` deltaP `20.3305` edge `0.0176` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.142` n `39` status `ready` deltaP `18.7579` edge `0.0545` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.1092` n `52` status `ready` deltaP `23.6379` edge `0.0218` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8907` n `39` status `ready` deltaP `15.8771` edge `0.003` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6154` n `57` status `ready` deltaP `3.5955` edge `0.1228` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4404` n `57` status `ready` deltaP `14.2242` edge `0.0016` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
