# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T22:07:27.911743+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10615`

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

- `news_risk_high->unknown_4h` score `702.5099` n `39` status `ready` deltaP `-1.2899` edge `58.5583` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `522.0132` n `52` status `ready` deltaP `2.4306` edge `43.4849` maxDD `0.0`
- `market_context_high->unknown_4h` score `199.8693` n `57` status `ready` deltaP `4.648` edge `16.6353` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `61.6186` n `57` status `ready` deltaP `3.845` edge `5.1163` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.7494` n `52` status `ready` deltaP `30.3819` edge `1.1099` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.047` n `52` status `ready` deltaP `31.0096` edge `0.9899` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.1261` n `52` status `ready` deltaP `15.7719` edge `0.652` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.044` n `52` status `ready` deltaP `20.9535` edge `0.161` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.7133` n `57` status `ready` deltaP `11.7832` edge `0.234` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.479` n `52` status `ready` deltaP `22.6229` edge `0.0945` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.8502` n `57` status `ready` deltaP `5.988` edge `0.4628` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.779` n `57` status `ready` deltaP `16.8191` edge `0.0609` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6892` n `39` status `ready` deltaP `21.9473` edge `0.0286` maxDD `-0.0649`
- `market_context_high->fx_4h` score `1.5039` n `57` status `ready` deltaP `20.7879` edge `0.0179` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4819` n `57` status `ready` deltaP `12.6431` edge `0.0818` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1386` n `52` status `ready` deltaP `24.1587` edge `0.0221` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.1238` n `39` status `ready` deltaP `18.453` edge `0.0542` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9309` n `39` status `ready` deltaP `16.3345` edge `0.0033` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6279` n `57` status `ready` deltaP `3.5955` edge `0.1244` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4452` n `57` status `ready` deltaP `14.2242` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
