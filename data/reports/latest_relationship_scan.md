# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T18:37:28.939433+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10460`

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

- `market_context_high->unknown_24h` score `464.5876` n `52` status `ready` deltaP `1.9097` edge `38.7029` maxDD `0.0`
- `market_context_high->unknown_4h` score `202.0148` n `57` status `ready` deltaP `4.4956` edge `16.8151` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `40.0547` n `57` status `ready` deltaP `2.9468` edge `3.3253` maxDD `-0.231`
- `market_context_high->equity_24h` score `17.001` n `52` status `ready` deltaP `32.8125` edge `1.198` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.8956` n `52` status `ready` deltaP `30.6624` edge `0.9796` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.8003` n `52` status `ready` deltaP `17.8552` edge `0.6943` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.3446` n `52` status `ready` deltaP `23.2105` edge `0.171` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.9007` n `57` status `ready` deltaP `12.8503` edge `0.2425` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7719` n `52` status `ready` deltaP `25.0534` edge `0.1027` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.073` n `57` status `ready` deltaP `7.5124` edge `0.4812` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7708` n `57` status `ready` deltaP `16.9716` edge `0.0592` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.684` n `57` status `ready` deltaP `22.7696` edge `0.0197` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4759` n `57` status `ready` deltaP `12.6431` edge `0.0813` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2806` n `52` status `ready` deltaP `26.5893` edge `0.0241` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6396` n `57` status `ready` deltaP `3.8949` edge `0.1239` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4836` n `57` status `ready` deltaP `14.6733` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.2428` n `37` status `ready` deltaP `7.655` edge `0.0058` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `0.0332` n `37` status `ready` deltaP `1.7761` edge `0.0143` maxDD `-0.0842`
- `market_context_high->fx_1h` score `0.0288` n `57` status `ready` deltaP `6.1824` edge `0.0016` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3148` n `57` status `ready` deltaP `2.7038` edge `0.0117` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
