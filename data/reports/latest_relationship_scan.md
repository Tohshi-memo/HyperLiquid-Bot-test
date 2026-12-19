# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T12:22:34.461248+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4324`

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

- `news_risk_high->unknown_4h` score `956.3712` n `39` status `ready` deltaP `7.2467` edge `79.6565` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `508.1909` n `36` status `ready` deltaP `6.0659` edge `42.3088` maxDD `0.0`
- `market_context_high->unknown_1h` score `258.6566` n `37` status `ready` deltaP `5.9395` edge `21.5343` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `210.4274` n `39` status `ready` deltaP `-1.6264` edge `17.5562` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `36.0018` n `44` status `ready` deltaP `10.7921` edge `2.9453` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `4.3575` n `36` status `ready` deltaP `16.0697` edge `0.322` maxDD `-2.2802`
- `market_context_high->unknown_4h` score `3.6111` n `37` status `ready` deltaP `-1.2772` edge `0.3589` maxDD `-1.9569`
- `market_context_high->commodity_24h` score `2.7049` n `36` status `ready` deltaP `23.8783` edge `0.1039` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.449` n `36` status `ready` deltaP `22.1307` edge `0.0984` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.2105` n `37` status `ready` deltaP `24.7775` edge `0.0401` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.8498` n `36` status `ready` deltaP `23.368` edge `0.0229` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3389` n `37` status `ready` deltaP `15.9209` edge `0.0272` maxDD `-0.4077`
- `market_context_high->crypto_major_24h` score `1.1365` n `36` status `ready` deltaP `15.8771` edge `0.097` maxDD `-6.9842`
- `market_context_high->commodity_4h` score `1.0291` n `37` status `ready` deltaP `8.3924` edge `0.0621` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `1.0234` n `39` status `ready` deltaP `16.4595` edge `0.0097` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.8811` n `39` status `ready` deltaP `23.0236` edge `-0.0143` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.8478` n `39` status `ready` deltaP `15.1149` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.5696` n `44` status `ready` deltaP `10.6151` edge `0.0024` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.047` n `36` status `ready` deltaP `13.446` edge `-0.0147` maxDD `-1.1797`
- `news_risk_high->commodity_4h` score `-0.0797` n `39` status `ready` deltaP `5.3432` edge `-0.0127` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
