# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T18:22:37.408244+00:00`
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

- `market_context_high->unknown_24h` score `463.8162` n `31` status `ready` deltaP `2.2569` edge `38.6363` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.6373` n `33` status `ready` deltaP `1.8477` edge `29.0513` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.7738` n `49` status `ready` deltaP `44.9193` edge `5.21` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `50.2704` n `49` status `ready` deltaP `37.5` edge `3.9392` maxDD `0.0`
- `market_context_high->equity_24h` score `30.1733` n `31` status `ready` deltaP `45.4861` edge `2.2112` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.0792` n `33` status `ready` deltaP `46.3784` edge `1.3085` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.9346` n `49` status `ready` deltaP `39.3637` edge `1.166` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.2414` n `49` status `ready` deltaP `32.0308` edge `0.9434` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.7893` n `49` status `ready` deltaP `1.4175` edge `1.0717` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `11.5688` n `31` status `ready` deltaP `34.2742` edge `0.7426` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `9.3651` n `49` status `ready` deltaP `28.3723` edge `0.6709` maxDD `-3.0365`
- `news_risk_high->metal_24h` score `9.2804` n `49` status `ready` deltaP `63.9314` edge `0.3514` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `7.5296` n `33` status `ready` deltaP `24.5381` edge `0.5146` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.7382` n `49` status `ready` deltaP `33.8861` edge `0.3012` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4353` n `49` status `ready` deltaP `44.0936` edge `0.1732` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2922` n `49` status `ready` deltaP `45.4704` edge `0.0735` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7568` n `33` status `ready` deltaP `11.8037` edge `0.2646` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4512` n `31` status `ready` deltaP `26.4504` edge `0.15` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8045` n `31` status `ready` deltaP `14.3593` edge `0.185` maxDD `-1.0949`
- `market_context_high->crypto_major_24h` score `2.7897` n `31` status `ready` deltaP `15.5578` edge `0.3754` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
