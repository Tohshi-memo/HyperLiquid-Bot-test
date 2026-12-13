# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T23:07:30.127268+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10733`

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

- `news_risk_high->unknown_4h` score `713.5214` n `39` status `ready` deltaP `-0.985` edge `59.4739` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `529.7688` n `52` status `ready` deltaP `2.4306` edge `44.1312` maxDD `0.0`
- `market_context_high->unknown_4h` score `210.8809` n `57` status `ready` deltaP `4.9529` edge `17.5509` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `61.5669` n `57` status `ready` deltaP `3.9947` edge `5.111` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6777` n `52` status `ready` deltaP `29.8611` edge `1.1074` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.1786` n `52` status `ready` deltaP `31.5304` edge `0.9974` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.9805` n `52` status `ready` deltaP `15.0774` edge `0.6445` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.0074` n `52` status `ready` deltaP `20.7799` edge `0.1591` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8231` n `57` status `ready` deltaP `12.2406` edge `0.2401` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.3995` n `52` status `ready` deltaP `21.9284` edge `0.0925` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9021` n `57` status `ready` deltaP `6.4453` edge `0.4664` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.773` n `57` status `ready` deltaP `16.8191` edge `0.0604` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6832` n `39` status `ready` deltaP `21.9473` edge `0.0281` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4963` n `57` status `ready` deltaP `12.7928` edge `0.082` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4503` n `57` status `ready` deltaP `20.1781` edge `0.0175` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1523` n `39` status `ready` deltaP `18.9103` edge `0.0548` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0994` n `52` status `ready` deltaP `23.4643` edge `0.0217` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8773` n `39` status `ready` deltaP `15.7247` edge `0.0029` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6162` n `57` status `ready` deltaP `3.5955` edge `0.1229` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4392` n `57` status `ready` deltaP `14.2242` edge `0.0015` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
