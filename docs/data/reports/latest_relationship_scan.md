# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T11:07:31.483778+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3797`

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

- `news_risk_high->unknown_4h` score `952.9898` n `39` status `ready` deltaP `7.3992` edge `79.3737` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `497.8481` n `36` status `ready` deltaP `6.0659` edge `41.4469` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.0758` n `37` status `ready` deltaP `6.0892` edge `21.2349` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `200.0846` n `39` status `ready` deltaP `-1.6264` edge `16.6943` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `48.9724` n `39` status `ready` deltaP `9.4849` edge `4.0349` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `4.7499` n `36` status `ready` deltaP `16.0697` edge `0.3547` maxDD `-2.2802`
- `market_context_high->commodity_24h` score `2.7049` n `36` status `ready` deltaP `23.8783` edge `0.1039` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.4718` n `36` status `ready` deltaP `22.1307` edge `0.1003` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2393` n `37` status `ready` deltaP `25.0769` edge `0.0405` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.869` n `36` status `ready` deltaP `23.368` edge `0.0245` maxDD `-0.2963`
- `market_context_high->crypto_major_24h` score `1.7209` n `36` status `ready` deltaP `15.8771` edge `0.1457` maxDD `-6.9842`
- `market_context_high->commodity_1h` score `1.315` n `37` status `ready` deltaP `15.6215` edge `0.0272` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0222` n `39` status `ready` deltaP `16.4595` edge `0.0096` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9853` n `37` status `ready` deltaP `7.9351` edge `0.0615` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.8811` n `39` status `ready` deltaP `23.0236` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7966` n `39` status `ready` deltaP `14.5052` edge `0.0043` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2569` n `39` status `ready` deltaP `8.5253` edge `0.0018` maxDD `-0.056`
- `market_context_high->unknown_4h` score `0.2297` n `37` status `ready` deltaP `-1.1247` edge `0.0761` maxDD `-1.9569`
- `market_context_high->fx_24h` score `-0.0043` n `36` status `ready` deltaP `12.5794` edge `-0.0155` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.1082` n `39` status `ready` deltaP `4.8859` edge `-0.0133` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
