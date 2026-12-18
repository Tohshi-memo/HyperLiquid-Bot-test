# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T04:07:54.854327+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8957`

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

- `news_risk_high->unknown_4h` score `894.0314` n `39` status `ready` deltaP `5.5699` edge `74.4727` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `857.8398` n `33` status `ready` deltaP `3.4722` edge `71.4635` maxDD `0.0`
- `news_risk_high->unknown_24h` score `555.3579` n `39` status `ready` deltaP `-4.2201` edge `46.3177` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `241.2743` n `38` status `ready` deltaP `-2.5273` edge `20.1725` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.7718` n `38` status `ready` deltaP `4.8692` edge `17.7177` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3258` n `39` status `ready` deltaP `7.8382` edge `0.992` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.8622` n `33` status `ready` deltaP `21.3384` edge `0.7456` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.668` n `33` status `ready` deltaP `17.3454` edge `0.5183` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.3152` n `33` status `ready` deltaP `19.2235` edge `0.2333` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1698` n `33` status `ready` deltaP `23.6585` edge `0.1482` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.577` n `33` status `ready` deltaP `28.6932` edge `0.048` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4466` n `33` status `ready` deltaP `30.3346` edge `0.1465` maxDD `-2.1381`
- `market_context_high->crypto_alt_1h` score `2.2901` n `38` status `ready` deltaP `25.3309` edge `0.045` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.2196` n `39` status `ready` deltaP `22.4092` edge `0.0332` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0594` n `38` status `ready` deltaP `13.1579` edge `0.023` maxDD `-0.4615`
- `news_risk_high->metal_4h` score `0.8078` n `39` status `ready` deltaP `15.8498` edge `-0.0042` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.5815` n `38` status `ready` deltaP `8.1996` edge `0.0602` maxDD `-0.8915`
- `news_risk_high->metal_1h` score `0.1759` n `39` status `ready` deltaP `7.4774` edge `-0.0016` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1328` n `39` status `ready` deltaP `6.7152` edge `0.0054` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
