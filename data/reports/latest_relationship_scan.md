# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T19:52:27.792639+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10618`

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

- `news_risk_high->unknown_4h` score `666.5213` n `34` status `ready` deltaP `0.3676` edge `55.5482` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `494.7412` n `52` status `ready` deltaP `1.9097` edge `41.2157` maxDD `0.0`
- `market_context_high->unknown_4h` score `205.5224` n `57` status `ready` deltaP `4.4956` edge `17.1074` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `51.3778` n `57` status `ready` deltaP `3.2462` edge `4.2669` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.5248` n `52` status `ready` deltaP `31.9444` edge `1.1641` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.952` n `52` status `ready` deltaP `30.6624` edge `0.9843` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.6435` n `52` status `ready` deltaP `17.3344` edge `0.6847` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2248` n `52` status `ready` deltaP `22.3424` edge `0.1668` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8729` n `57` status `ready` deltaP `12.6979` edge `0.2412` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6676` n `52` status `ready` deltaP `24.1854` edge `0.0998` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.033` n `57` status `ready` deltaP `7.2075` edge `0.4781` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.7734` n `34` status `ready` deltaP `23.2245` edge `0.0271` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.7208` n `57` status `ready` deltaP `16.3618` edge `0.0591` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6292` n `57` status `ready` deltaP `22.1598` edge `0.0192` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5011` n `57` status `ready` deltaP `12.7928` edge `0.0824` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.23` n `52` status `ready` deltaP `25.7212` edge `0.0234` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.8406` n `34` status `ready` deltaP `13.2622` edge `0.0525` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6731` n `57` status `ready` deltaP `4.0446` edge `0.1272` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4584` n `57` status `ready` deltaP `14.3739` edge `0.0021` maxDD `-1.4446`
- `news_risk_high->fx_4h` score `0.4318` n `34` status `ready` deltaP `13.1815` edge `0.0021` maxDD `-0.1029`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
