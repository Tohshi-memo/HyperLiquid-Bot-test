# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T02:07:40.526890+00:00`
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

- `news_risk_high->unknown_4h` score `721.0572` n `39` status `ready` deltaP `-0.2228` edge `60.0968` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `551.9452` n `52` status `ready` deltaP `3.125` edge `45.9746` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.4167` n `57` status `ready` deltaP `5.7151` edge `18.1738` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `72.0753` n `57` status `ready` deltaP `3.9947` edge `5.9867` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6456` n `52` status `ready` deltaP `29.3403` edge `1.1082` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4686` n `52` status `ready` deltaP `32.9193` edge `1.0123` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.4962` n `52` status `ready` deltaP `13.6885` edge `0.6134` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1995` n `57` status `ready` deltaP `13.765` edge `0.2613` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.7828` n `52` status `ready` deltaP `19.2174` edge `0.1508` maxDD `-1.0949`
- `market_context_high->crypto_major_4h` score `2.2109` n `57` status `ready` deltaP `8.2745` edge `0.4938` maxDD `-13.5743`
- `market_context_high->index_24h` score `2.1759` n `52` status `ready` deltaP `20.0187` edge `0.0866` maxDD `-0.432`
- `market_context_high->metal_4h` score `1.6528` n `57` status `ready` deltaP `15.7521` edge `0.0575` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5631` n `39` status `ready` deltaP `20.8803` edge `0.0252` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5443` n `57` status `ready` deltaP `12.9425` edge `0.085` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4173` n `57` status `ready` deltaP `19.7208` edge `0.0178` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1937` n `39` status `ready` deltaP `19.0627` edge `0.0591` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0746` n `52` status `ready` deltaP `22.9434` edge `0.022` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8444` n `39` status `ready` deltaP `15.2674` edge `0.0032` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6941` n `57` status `ready` deltaP `4.0446` edge `0.1299` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4333` n `57` status `ready` deltaP `14.0745` edge `0.002` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
