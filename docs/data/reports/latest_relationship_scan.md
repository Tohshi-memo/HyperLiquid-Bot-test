# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T18:52:24.048792+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10462`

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

- `news_risk_high->unknown_4h` score `725.9221` n `30` status `ready` deltaP `-0.4167` edge `60.5035` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `471.9532` n `52` status `ready` deltaP `1.9097` edge `39.3167` maxDD `0.0`
- `market_context_high->unknown_4h` score `202.1996` n `57` status `ready` deltaP `4.4956` edge `16.8305` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `43.7003` n `57` status `ready` deltaP `3.0965` edge `3.6281` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.9103` n `52` status `ready` deltaP `32.6389` edge `1.1916` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9076` n `52` status `ready` deltaP `30.6624` edge `0.9806` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.7871` n `52` status `ready` deltaP `17.8552` edge `0.6932` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.3199` n `52` status `ready` deltaP `23.0369` edge `0.1701` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8861` n `57` status `ready` deltaP `12.6979` edge `0.2423` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.752` n `52` status `ready` deltaP `24.8798` edge `0.1022` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0722` n `57` status `ready` deltaP `7.5124` edge `0.4811` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7574` n `57` status `ready` deltaP `16.8191` edge `0.0591` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6706` n `57` status `ready` deltaP `22.6171` edge `0.0196` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.5169` n `30` status `ready` deltaP `20.1524` edge `0.0262` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4544` n `57` status `ready` deltaP `12.4934` edge `0.0805` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2708` n `52` status `ready` deltaP `26.4156` edge `0.024` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.1687` n `30` status `ready` deltaP `16.5955` edge `0.0578` maxDD `-0.1552`
- `market_context_high->crypto_major_1h` score `0.6294` n `57` status `ready` deltaP `3.7452` edge `0.1236` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4848` n `57` status `ready` deltaP `14.6733` edge `0.0023` maxDD `-1.4446`
- `news_risk_high->fx_4h` score `0.3857` n `30` status `ready` deltaP `12.2662` edge `0.0023` maxDD `-0.1029`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
