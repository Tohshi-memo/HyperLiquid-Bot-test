# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T12:52:31.247838+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10456`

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

- `market_context_high->unknown_24h` score `951.7386` n `34` status `ready` deltaP `2.2569` edge `79.2965` maxDD `0.0`
- `market_context_high->unknown_4h` score `197.2506` n `57` status `ready` deltaP `4.3432` edge `16.4191` maxDD `-0.5073`
- `market_context_high->equity_24h` score `27.2192` n `34` status `ready` deltaP `36.8056` edge `2.0229` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.7344` n `34` status `ready` deltaP `37.6838` edge `1.317` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `9.604` n `34` status `ready` deltaP `15.911` edge `0.9409` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9865` n `34` status `ready` deltaP `22.6512` edge `0.1366` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7168` n `34` status `ready` deltaP `12.6634` edge `0.189` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7044` n `57` status `ready` deltaP `11.3259` edge `0.2363` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.2103` n `34` status `ready` deltaP `27.6859` edge `0.0368` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `1.947` n `57` status `ready` deltaP `7.055` edge `0.4681` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6906` n `57` status `ready` deltaP `16.2094` edge `0.0576` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.606` n `57` status `ready` deltaP `21.8549` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5131` n `57` status `ready` deltaP `12.9425` edge `0.0824` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.6972` n `57` status `ready` deltaP `4.344` edge `0.1283` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4979` n `57` status `ready` deltaP `14.823` edge `0.0024` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0038` n `57` status `ready` deltaP `5.5836` edge `0.0014` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.4192` n `57` status `ready` deltaP `1.0269` edge `0.0095` maxDD `-0.2734`
- `market_context_high->unknown_1h` score `-0.7501` n `57` status `ready` deltaP `2.6474` edge `-0.0731` maxDD `-0.231`
- `market_context_high->metal_1h` score `-0.8294` n `57` status `ready` deltaP `-7.8947` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.0355` n `57` status `ready` deltaP `-2.5567` edge `0.0123` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
