# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T03:07:23.265366+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8981`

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

- `news_risk_high->unknown_4h` score `885.9184` n `39` status `ready` deltaP `5.7223` edge `73.7956` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `858.1698` n `33` status `ready` deltaP `3.4722` edge `71.491` maxDD `0.0`
- `news_risk_high->unknown_24h` score `555.6879` n `39` status `ready` deltaP `-4.2201` edge `46.3452` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.1613` n `38` status `ready` deltaP `-2.3749` edge `19.4954` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.6734` n `38` status `ready` deltaP `4.8692` edge `17.7095` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.2274` n `39` status `ready` deltaP `7.8382` edge `0.9838` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.9414` n `33` status `ready` deltaP `21.3384` edge `0.7522` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.6344` n `33` status `ready` deltaP `17.3454` edge `0.5155` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.3176` n `33` status `ready` deltaP `19.2235` edge `0.2335` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1218` n `33` status `ready` deltaP `23.6585` edge `0.1442` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.5794` n `33` status `ready` deltaP `28.6932` edge `0.0482` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5036` n `33` status `ready` deltaP `30.3346` edge `0.1538` maxDD `-2.1381`
- `market_context_high->crypto_alt_1h` score `2.2553` n `38` status `ready` deltaP `25.1812` edge `0.0431` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.2765` n `39` status `ready` deltaP `22.4092` edge `0.0405` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.0894` n `38` status `ready` deltaP `13.4573` edge `0.0235` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0877` n `39` status `ready` deltaP `17.8588` edge `0.0062` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.7231` n `39` status `ready` deltaP `15.24` edge `-0.0072` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.6343` n `38` status `ready` deltaP `8.8093` edge `0.0629` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.1856` n `39` status `ready` deltaP `7.3249` edge `0.0081` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1564` n `39` status `ready` deltaP `7.178` edge `-0.0021` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
