# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T15:07:27.594239+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10428`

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

- `market_context_high->unknown_24h` score `643.1303` n `43` status `ready` deltaP `2.0833` edge `53.5803` maxDD `0.0`
- `market_context_high->unknown_4h` score `217.4036` n `57` status `ready` deltaP `4.4956` edge `18.0975` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `31.0343` n `57` status `ready` deltaP `2.7971` edge `2.5746` maxDD `-0.231`
- `market_context_high->equity_24h` score `21.7146` n `43` status `ready` deltaP `35.2431` edge `1.5746` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.0507` n `43` status `ready` deltaP `37.9522` edge `1.1749` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.5698` n `43` status `ready` deltaP `21.988` edge `0.8142` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.327` n `43` status `ready` deltaP `20.9504` edge `0.1846` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.0635` n `43` status `ready` deltaP `26.0134` edge `0.1206` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.8615` n `57` status `ready` deltaP `12.2406` edge `0.2433` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `2.0859` n `57` status `ready` deltaP `7.9697` edge `0.4798` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7026` n `57` status `ready` deltaP `16.2094` edge `0.0586` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.6182` n `57` status `ready` deltaP `22.0074` edge `0.0193` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.4616` n `57` status `ready` deltaP `12.4934` edge `0.0811` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.4481` n `43` status `ready` deltaP `28.8962` edge `0.0302` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.6341` n `57` status `ready` deltaP `3.8949` edge `0.1232` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4716` n `57` status `ready` deltaP `14.5236` edge `0.0022` maxDD `-1.4446`
- `market_context_high->fx_1h` score `-0.0031` n `57` status `ready` deltaP `5.5836` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.3496` n `57` status `ready` deltaP `2.094` edge `0.0113` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8037` n `57` status `ready` deltaP `-7.4456` edge `0.0015` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-0.8171` n `57` status `ready` deltaP `-1.6421` edge `0.0244` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
