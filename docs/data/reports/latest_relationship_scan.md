# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T09:37:30.073054+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9590`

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

- `market_context_high->unknown_24h` score `1027.7226` n `33` status `ready` deltaP `2.2569` edge `85.6285` maxDD `0.0`
- `market_context_high->unknown_4h` score `212.1968` n `53` status `ready` deltaP `4.2108` edge `17.6655` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2581` n `33` status `ready` deltaP `38.5417` edge `2.0979` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.2101` n `33` status `ready` deltaP `37.5947` edge `1.2739` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.6448` n `33` status `ready` deltaP `14.9306` edge `0.8675` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.4246` n `53` status `ready` deltaP `13.846` edge `0.2438` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9601` n `33` status `ready` deltaP `22.1118` edge `0.138` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.6516` n `53` status `ready` deltaP `9.3103` edge `0.4912` maxDD `-10.7326`
- `market_context_high->fx_24h` score `2.3566` n `33` status `ready` deltaP `29.2298` edge `0.0387` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1011` n `53` status `ready` deltaP `20.3261` edge `0.0602` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0493` n `53` status `ready` deltaP `27.1112` edge `0.0212` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7718` n `33` status `ready` deltaP `12.6263` edge `0.19` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.1306` n `57` status `ready` deltaP `11.1461` edge `0.0625` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4812` n `57` status `ready` deltaP `14.6733` edge `0.002` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.4275` n `57` status `ready` deltaP `3.1464` edge `0.1017` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.0055` n `57` status `ready` deltaP `5.7333` edge `0.0016` maxDD `-0.1294`
- `market_context_high->unknown_1h` score `-0.0985` n `57` status `ready` deltaP `2.9468` edge `-0.0208` maxDD `-0.231`
- `market_context_high->index_4h` score `-0.8261` n `53` status `ready` deltaP `-0.8485` edge `0.0069` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8457` n `57` status `ready` deltaP `-8.1941` edge `0.0011` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.181` n `53` status `ready` deltaP `-2.8302` edge `0.002` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
