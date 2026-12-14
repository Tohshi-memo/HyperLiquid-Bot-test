# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T01:22:25.518611+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `719.766` n `39` status `ready` deltaP `-0.2228` edge `59.9892` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `550.9468` n `52` status `ready` deltaP `3.125` edge `45.8914` maxDD `0.0`
- `market_context_high->unknown_4h` score `217.1255` n `57` status `ready` deltaP `5.7151` edge `18.0662` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `72.1917` n `57` status `ready` deltaP `4.1444` edge `5.9954` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.5188` n `52` status `ready` deltaP `28.8194` edge `1.1011` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.3765` n `52` status `ready` deltaP `32.3985` edge `1.0081` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.5785` n `52` status `ready` deltaP `13.8621` edge `0.6191` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.0911` n `57` status `ready` deltaP `13.4601` edge `0.2543` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.784` n `52` status `ready` deltaP `19.2174` edge `0.1509` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.2133` n `52` status `ready` deltaP `20.3659` edge `0.0874` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0889` n `57` status `ready` deltaP `7.8172` edge `0.4812` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6456` n `57` status `ready` deltaP `15.7521` edge `0.0569` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5559` n `39` status `ready` deltaP `20.8803` edge `0.0246` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4687` n `57` status `ready` deltaP `12.6431` edge `0.0807` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4137` n `57` status `ready` deltaP `19.7208` edge `0.0175` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1883` n `39` status `ready` deltaP `19.0627` edge `0.0584` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0625` n `52` status `ready` deltaP `22.7698` edge `0.0216` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8408` n `39` status `ready` deltaP `15.2674` edge `0.0029` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6061` n `57` status `ready` deltaP `3.5955` edge `0.1216` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4009` n `57` status `ready` deltaP `13.7751` edge `0.0013` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
