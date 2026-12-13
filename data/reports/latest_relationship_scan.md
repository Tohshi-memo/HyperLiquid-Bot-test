# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T16:07:24.659970+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10520`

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

- `market_context_high->unknown_24h` score `629.7095` n `47` status `ready` deltaP `2.0833` edge `52.4619` maxDD `0.0`
- `market_context_high->unknown_4h` score `198.6656` n `57` status `ready` deltaP `4.4956` edge `16.536` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `34.5731` n `57` status `ready` deltaP `2.9468` edge `2.8685` maxDD `-0.231`
- `market_context_high->equity_24h` score `19.7319` n `47` status `ready` deltaP `34.5486` edge `1.414` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `16.1797` n `47` status `ready` deltaP `38.1501` edge `1.101` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.0169` n `47` status `ready` deltaP `22.0375` edge `0.7678` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.49` n `47` status `ready` deltaP `23.4227` edge `0.1817` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0494` n `47` status `ready` deltaP `26.9023` edge `0.1135` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8593` n `57` status `ready` deltaP `12.393` edge `0.2421` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0669` n `57` status `ready` deltaP `7.6648` edge `0.4794` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7184` n `57` status `ready` deltaP `16.3618` edge `0.0589` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6194` n `57` status `ready` deltaP `22.0074` edge `0.0194` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5707` n `57` status `ready` deltaP `13.0922` edge `0.0862` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4875` n `47` status `ready` deltaP `29.983` edge `0.028` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6918` n `57` status `ready` deltaP `4.1943` edge `0.1286` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4836` n `57` status `ready` deltaP `14.6733` edge `0.0022` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.4679` n `31` status `ready` deltaP `11.8891` edge `0.0063` maxDD `-0.0457`
- `news_risk_high->commodity_1h` score `0.3191` n `31` status `ready` deltaP `6.92` edge `0.0165` maxDD `-0.0707`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3235` n `57` status `ready` deltaP `2.5513` edge `0.0116` maxDD `-0.2734`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
