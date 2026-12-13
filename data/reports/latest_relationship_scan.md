# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T21:07:24.380978+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10589`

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

- `news_risk_high->unknown_4h` score `769.5074` n `37` status `ready` deltaP `0.8446` edge `64.1272` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `504.7926` n `52` status `ready` deltaP `2.2569` edge `42.051` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.5944` n `57` status `ready` deltaP `4.4956` edge `16.3634` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `58.2166` n `57` status `ready` deltaP `3.3959` edge `4.8358` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.0077` n `52` status `ready` deltaP `31.0764` edge `1.1268` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9585` n `52` status `ready` deltaP `30.4888` edge `0.986` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.352` n `52` status `ready` deltaP `16.4663` edge `0.6662` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.1121` n `52` status `ready` deltaP `21.4744` edge `0.1632` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7567` n `57` status `ready` deltaP `11.9357` edge `0.2366` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.5598` n `52` status `ready` deltaP `23.3173` edge `0.0966` maxDD `-0.432`
- `news_risk_high->metal_4h` score `1.9849` n `37` status `ready` deltaP `25.5233` edge `0.0294` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.9278` n `57` status `ready` deltaP `6.4453` edge `0.4697` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7522` n `57` status `ready` deltaP `16.5143` edge `0.0607` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5598` n `57` status `ready` deltaP `21.3976` edge `0.0185` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4891` n `57` status `ready` deltaP `12.6431` edge `0.0824` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1786` n `52` status `ready` deltaP `24.8531` edge `0.0226` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.018` n `37` status `ready` deltaP `16.5541` edge `0.0533` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6528` n `57` status `ready` deltaP `3.7452` edge `0.1266` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5449` n `37` status `ready` deltaP `15.281` edge `0.0026` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4452` n `57` status `ready` deltaP `14.2242` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
