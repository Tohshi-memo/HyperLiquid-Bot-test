# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T21:52:37.848100+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9065`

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

- `market_context_high->unknown_24h` score `936.5598` n `33` status `ready` deltaP `3.4722` edge `78.0235` maxDD `0.0`
- `news_risk_high->unknown_4h` score `880.869` n `39` status `ready` deltaP `5.8748` edge `73.3738` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `634.0779` n `39` status `ready` deltaP `-4.2201` edge `52.8777` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `228.1119` n `38` status `ready` deltaP `-2.2224` edge `19.0736` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `207.7053` n `38` status `ready` deltaP `5.468` edge `17.2915` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.4284` n `33` status `ready` deltaP `21.6856` edge `0.8738` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.9398` n `33` status `ready` deltaP `19.4287` edge `0.6104` maxDD `-4.5951`
- `news_risk_high->unknown_1h` score `7.2594` n `39` status `ready` deltaP `8.437` edge `0.5658` maxDD `-0.7014`
- `market_context_high->equity_24h` score `3.8228` n `33` status `ready` deltaP `19.2235` edge `0.2756` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.1218` n `33` status `ready` deltaP `23.6585` edge `0.1442` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.0756` n `33` status `ready` deltaP `33.4596` edge `0.2063` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.6322` n `33` status `ready` deltaP `28.6932` edge `0.0526` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2085` n `38` status `ready` deltaP `25.3309` edge `0.0382` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.8485` n `39` status `ready` deltaP `25.5342` edge `0.093` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2187` n `38` status `ready` deltaP `14.8046` edge `0.0253` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0633` n `39` status `ready` deltaP `17.554` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.79` n `38` status `ready` deltaP `10.3337` edge `0.0727` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.7045` n `39` status `ready` deltaP `14.7827` edge `-0.0057` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3413` n `39` status `ready` deltaP `8.8493` edge `0.0179` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1502` n `39` status `ready` deltaP `6.8786` edge `-0.0009` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
