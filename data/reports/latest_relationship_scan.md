# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T17:22:25.705377+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10478`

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

- `market_context_high->unknown_24h` score `446.2492` n `52` status `ready` deltaP `1.9097` edge `37.1747` maxDD `0.0`
- `market_context_high->unknown_4h` score `200.7296` n `57` status `ready` deltaP `4.4956` edge `16.708` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `37.2335` n `57` status `ready` deltaP `2.9468` edge `3.0902` maxDD `-0.231`
- `market_context_high->equity_24h` score `17.4796` n `52` status `ready` deltaP `33.6806` edge `1.2321` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9275` n `52` status `ready` deltaP `30.836` edge `0.9811` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `7.0438` n `52` status `ready` deltaP `18.7232` edge `0.7088` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.4704` n `52` status `ready` deltaP `24.0785` edge `0.1757` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.8761` n `52` status `ready` deltaP `25.9215` edge `0.1056` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8413` n `57` status `ready` deltaP `12.393` edge `0.2406` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.085` n `57` status `ready` deltaP `7.8172` edge `0.4807` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.783` n `57` status `ready` deltaP `17.124` edge `0.0592` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.684` n `57` status `ready` deltaP `22.7696` edge `0.0197` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5538` n `57` status `ready` deltaP `13.2419` edge `0.0838` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.3312` n `52` status `ready` deltaP `27.4573` edge `0.0248` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.7035` n `57` status `ready` deltaP `4.4937` edge `0.1281` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.1944` n `36` status `ready` deltaP `6.7532` edge `0.0056` maxDD `-0.056`
- `news_risk_high->commodity_1h` score `0.0879` n `36` status `ready` deltaP `2.8276` edge `0.0143` maxDD `-0.0841`
- `market_context_high->fx_1h` score `0.0366` n `57` status `ready` deltaP `6.3321` edge `0.0016` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3061` n `57` status `ready` deltaP `2.8562` edge `0.0118` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
