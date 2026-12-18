# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T02:52:27.043166+00:00`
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

- `news_risk_high->unknown_4h` score `886.0386` n `39` status `ready` deltaP `5.8748` edge `73.8046` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `863.9586` n `33` status `ready` deltaP `3.4722` edge `71.9734` maxDD `0.0`
- `news_risk_high->unknown_24h` score `561.4767` n `39` status `ready` deltaP `-4.2201` edge `46.8276` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.2815` n `38` status `ready` deltaP `-2.2224` edge `19.5044` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.755` n `38` status `ready` deltaP `4.8692` edge `17.7163` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.309` n `39` status `ready` deltaP `7.8382` edge `0.9906` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.9606` n `33` status `ready` deltaP `21.3384` edge `0.7538` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.6073` n `33` status `ready` deltaP `17.1717` edge `0.5144` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.3116` n `33` status `ready` deltaP `19.2235` edge `0.233` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1098` n `33` status `ready` deltaP `23.6585` edge `0.1432` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.5782` n `33` status `ready` deltaP `28.6932` edge `0.0481` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5176` n `33` status `ready` deltaP `30.3346` edge `0.1556` maxDD `-2.1381`
- `market_context_high->crypto_alt_1h` score `2.2277` n `38` status `ready` deltaP `25.0315` edge `0.0418` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.2906` n `39` status `ready` deltaP `22.4092` edge `0.0423` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1013` n `38` status `ready` deltaP `13.607` edge `0.0235` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1011` n `39` status `ready` deltaP `18.0113` edge `0.0063` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.7037` n `39` status `ready` deltaP `15.0876` edge `-0.0078` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.6374` n `38` status `ready` deltaP `8.8093` edge `0.0633` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.1887` n `39` status `ready` deltaP `7.3249` edge `0.0085` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1471` n `39` status `ready` deltaP `7.0283` edge `-0.0023` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
