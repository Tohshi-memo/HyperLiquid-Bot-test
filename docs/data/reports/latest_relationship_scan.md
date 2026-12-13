# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T10:07:25.429509+00:00`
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

- `market_context_high->unknown_24h` score `1023.1314` n `33` status `ready` deltaP `2.2569` edge `85.2459` maxDD `0.0`
- `market_context_high->unknown_4h` score `221.1123` n `55` status `ready` deltaP `4.2794` edge `18.408` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2569` n `33` status `ready` deltaP `38.5417` edge `2.0978` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `18.3853` n `33` status `ready` deltaP `37.5947` edge `1.2885` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.868` n `33` status `ready` deltaP `14.9306` edge `0.8861` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.9637` n `33` status `ready` deltaP `22.1118` edge `0.1383` maxDD `-0.432`
- `market_context_high->crypto_alt_4h` score `2.9259` n `55` status `ready` deltaP `11.8182` edge `0.2265` maxDD `-2.2502`
- `market_context_high->fx_24h` score `2.3252` n `33` status `ready` deltaP `28.8826` edge `0.0384` maxDD `-0.3081`
- `market_context_high->crypto_major_4h` score `2.2001` n `55` status `ready` deltaP `7.4196` edge `0.4654` maxDD `-11.6241`
- `market_context_high->metal_4h` score `1.8953` n `55` status `ready` deltaP `18.0238` edge `0.0584` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.8068` n `55` status `ready` deltaP `24.2295` edge `0.0202` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7749` n `33` status `ready` deltaP `12.6263` edge `0.1904` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.1893` n `57` status `ready` deltaP `11.4455` edge `0.0654` maxDD `-2.0741`
- `market_context_high->unknown_1h` score `0.9059` n `57` status `ready` deltaP `2.9468` edge `0.0629` maxDD `-0.231`
- `market_context_high->commodity_1h` score `0.4824` n `57` status `ready` deltaP `14.6733` edge `0.0021` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.4758` n `57` status `ready` deltaP `3.4458` edge `0.1059` maxDD `-2.4297`
- `market_context_high->fx_1h` score `0.0047` n `57` status `ready` deltaP `5.7333` edge `0.0015` maxDD `-0.1294`
- `market_context_high->index_4h` score `-0.6652` n `55` status `ready` deltaP `1.0726` edge `0.0075` maxDD `-0.2734`
- `market_context_high->metal_1h` score `-0.8372` n `57` status `ready` deltaP `-8.0444` edge `0.0012` maxDD `-1.0585`
- `market_context_high->equity_4h` score `-1.1785` n `55` status `ready` deltaP `-2.5749` edge `0.0005` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
