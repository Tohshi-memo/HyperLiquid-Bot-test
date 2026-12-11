# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T19:52:29.287976+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `466.0679` n `31` status `ready` deltaP `2.0833` edge `38.8251` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.2455` n `33` status `ready` deltaP `1.3904` edge `29.0217` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `63.7862` n `49` status `ready` deltaP `44.9193` edge `5.1277` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `49.1592` n `49` status `ready` deltaP `37.5` edge `3.8466` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9173` n `31` status `ready` deltaP `44.7917` edge `2.1945` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.2777` n `33` status `ready` deltaP `45.4638` edge `1.2478` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.6787` n `49` status `ready` deltaP `38.6693` edge `1.1493` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.571` n `49` status `ready` deltaP `0.669` edge `1.0585` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `12.4398` n `49` status `ready` deltaP `31.1162` edge `0.8827` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `10.4576` n `31` status `ready` deltaP `34.2742` edge `0.65` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2732` n `49` status `ready` deltaP `63.9314` edge `0.3508` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `8.5395` n `49` status `ready` deltaP `27.4577` edge `0.6082` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `6.704` n `33` status `ready` deltaP `23.6235` edge `0.4519` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.8882` n `49` status `ready` deltaP `33.8861` edge `0.3137` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3328` n `49` status `ready` deltaP `43.052` edge `0.1716` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.234` n `49` status `ready` deltaP `45.0131` edge `0.0717` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.71` n `33` status `ready` deltaP `11.8037` edge `0.2607` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3487` n `31` status `ready` deltaP `25.4088` edge `0.1484` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7973` n `31` status `ready` deltaP `14.3593` edge `0.1844` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.646` n `49` status `ready` deltaP `32.9704` edge `0.0188` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
