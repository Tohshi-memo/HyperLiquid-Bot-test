# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T17:37:29.017093+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10456`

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

- `market_context_high->unknown_24h` score `446.188` n `52` status `ready` deltaP `1.9097` edge `37.1696` maxDD `0.0`
- `market_context_high->unknown_4h` score `201.6332` n `57` status `ready` deltaP `4.4956` edge `16.7833` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `37.3535` n `57` status `ready` deltaP `2.9468` edge `3.1002` maxDD `-0.231`
- `market_context_high->equity_24h` score `17.389` n `52` status `ready` deltaP `33.5069` edge `1.2257` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9016` n `52` status `ready` deltaP `30.6624` edge `0.9801` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.9927` n `52` status `ready` deltaP `18.5496` edge `0.7057` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.447` n `52` status `ready` deltaP `23.9049` edge `0.1749` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.8562` n `52` status `ready` deltaP `25.7479` edge `0.1051` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8425` n `57` status `ready` deltaP `12.393` edge `0.2407` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0739` n `57` status `ready` deltaP `7.6648` edge `0.4803` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7952` n `57` status `ready` deltaP `17.2765` edge `0.0592` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6974` n `57` status `ready` deltaP `22.922` edge `0.0198` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5311` n `57` status `ready` deltaP `13.0922` edge `0.0829` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.3214` n `52` status `ready` deltaP `27.2837` edge `0.0247` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6887` n `57` status `ready` deltaP `4.344` edge `0.1272` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4836` n `57` status `ready` deltaP `14.6733` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.2584` n `37` status `ready` deltaP `7.9544` edge `0.0058` maxDD `-0.056`
- `market_context_high->fx_1h` score `0.0366` n `57` status `ready` deltaP `6.3321` edge `0.0016` maxDD `-0.1294`
- `news_risk_high->commodity_1h` score `0.0332` n `37` status `ready` deltaP `1.7761` edge `0.0143` maxDD `-0.0842`
- `market_context_high->index_4h` score `-0.3061` n `57` status `ready` deltaP `2.8562` edge `0.0118` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
