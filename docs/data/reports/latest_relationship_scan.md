# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T09:52:28.145906+00:00`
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

- `market_context_high->unknown_24h` score `1025.4258` n `33` status `ready` deltaP `2.2569` edge `85.4371` maxDD `0.0`
- `market_context_high->unknown_4h` score `198.1188` n `54` status `ready` deltaP `4.2457` edge `16.4921` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2581` n `33` status `ready` deltaP `38.5417` edge `2.0979` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.3037` n `33` status `ready` deltaP `37.5947` edge `1.2817` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.76` n `33` status `ready` deltaP `14.9306` edge `0.8771` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2042` n `54` status `ready` deltaP `12.8106` edge `0.2365` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9613` n `33` status `ready` deltaP `22.1118` edge `0.1381` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.4585` n `54` status `ready` deltaP `8.3447` edge `0.4812` maxDD `-11.0641`
- `market_context_high->fx_24h` score `2.3403` n `33` status `ready` deltaP `29.0562` edge `0.0385` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9975` n `54` status `ready` deltaP `19.1509` edge `0.0594` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.9259` n `54` status `ready` deltaP `25.6437` edge `0.0207` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7734` n `33` status `ready` deltaP `12.6263` edge `0.1902` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.1629` n `57` status `ready` deltaP `11.2958` edge `0.0642` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4824` n `57` status `ready` deltaP `14.6733` edge `0.0021` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.4548` n `57` status `ready` deltaP `3.2961` edge `0.1042` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.0055` n `57` status `ready` deltaP `5.7333` edge `0.0016` maxDD `-0.1294`
- `market_context_high->unknown_1h` score `-0.0421` n `57` status `ready` deltaP `2.9468` edge `-0.0161` maxDD `-0.231`
- `market_context_high->index_4h` score `-0.743` n `54` status `ready` deltaP `0.1298` edge `0.0073` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.0979` n `54` status `ready` deltaP `-1.8519` edge `0.0024` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
