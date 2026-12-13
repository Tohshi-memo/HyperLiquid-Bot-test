# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T19:37:30.070020+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10616`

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

- `news_risk_high->unknown_4h` score `703.881` n `33` status `ready` deltaP `0.1894` edge `58.6627` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `491.452` n `52` status `ready` deltaP `1.9097` edge `40.9416` maxDD `0.0`
- `market_context_high->unknown_4h` score `205.1732` n `57` status `ready` deltaP `4.4956` edge `17.0783` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `51.025` n `57` status `ready` deltaP `3.2462` edge `4.2375` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.6274` n `52` status `ready` deltaP `32.1181` edge `1.1715` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9364` n `52` status `ready` deltaP `30.6624` edge `0.983` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.685` n `52` status `ready` deltaP `17.508` edge `0.687` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2482` n `52` status `ready` deltaP `22.516` edge `0.1676` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8717` n `57` status `ready` deltaP `12.6979` edge `0.2411` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6887` n `52` status `ready` deltaP `24.359` edge `0.1004` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0448` n `57` status `ready` deltaP `7.3599` edge `0.4786` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7196` n `57` status `ready` deltaP `16.3618` edge `0.059` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.7069` n `33` status `ready` deltaP `22.4224` edge `0.0269` maxDD `-0.0649`
- `market_context_high->fx_4h` score `1.6426` n `57` status `ready` deltaP `22.3122` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4771` n `57` status `ready` deltaP `12.6431` edge `0.0814` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2406` n `52` status `ready` deltaP `25.8948` edge `0.0236` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.7697` n `33` status `ready` deltaP `11.8994` edge `0.0525` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6559` n `57` status `ready` deltaP `3.8949` edge `0.126` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4728` n `57` status `ready` deltaP `14.5236` edge `0.0023` maxDD `-1.4446`
- `news_risk_high->fx_4h` score `0.3841` n `33` status `ready` deltaP `12.2644` edge `0.0021` maxDD `-0.1029`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
