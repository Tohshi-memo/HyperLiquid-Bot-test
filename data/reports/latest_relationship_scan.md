# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T00:07:31.470231+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10858`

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

- `news_risk_high->unknown_4h` score `718.51` n `39` status `ready` deltaP `-0.8325` edge `59.8886` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `540.768` n `52` status `ready` deltaP `2.4306` edge `45.0478` maxDD `0.0`
- `market_context_high->unknown_4h` score `215.8695` n `57` status `ready` deltaP `5.1054` edge `17.9656` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `66.9621` n `57` status `ready` deltaP `4.1444` edge `5.5596` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6` n `52` status `ready` deltaP `29.3403` edge `1.1044` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.2422` n `52` status `ready` deltaP `31.5304` edge `1.0027` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.8627` n `52` status `ready` deltaP `14.7302` edge `0.637` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `2.9715` n `57` status `ready` deltaP `12.8503` edge `0.2484` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.9194` n `52` status `ready` deltaP `20.0855` edge `0.1564` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.3175` n `52` status `ready` deltaP `21.234` edge `0.0903` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9938` n `57` status `ready` deltaP `7.055` edge `0.4741` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7414` n `57` status `ready` deltaP `16.5143` edge `0.0598` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6517` n `39` status `ready` deltaP `21.6425` edge `0.0275` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5419` n `57` status `ready` deltaP `13.0922` edge `0.0838` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4125` n `57` status `ready` deltaP `19.7208` edge `0.0174` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1742` n `39` status `ready` deltaP `19.0627` edge `0.0566` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0609` n `52` status `ready` deltaP `22.7698` edge `0.0214` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8396` n `39` status `ready` deltaP `15.2674` edge `0.0028` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6661` n `57` status `ready` deltaP `4.0446` edge `0.1263` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4237` n `57` status `ready` deltaP `14.0745` edge `0.0012` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
