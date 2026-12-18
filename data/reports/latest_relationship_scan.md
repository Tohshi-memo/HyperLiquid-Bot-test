# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T11:37:34.278838+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5570`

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

- `news_risk_high->unknown_4h` score `966.5336` n `39` status `ready` deltaP `6.9418` edge `80.5054` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `459.0745` n `31` status `ready` deltaP `3.6458` edge `38.2319` maxDD `0.0`
- `news_risk_high->unknown_24h` score `410.1154` n `39` status `ready` deltaP `-4.0465` edge `34.213` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.7354` n `36` status `ready` deltaP `5.489` edge `21.3772` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `42.1984` n `39` status `ready` deltaP `9.3352` edge `3.4714` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.3755` n `31` status `ready` deltaP `18.8844` edge `0.7214` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.8222` n `31` status `ready` deltaP `19.5788` edge `0.5996` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.0423` n `31` status `ready` deltaP `35.4615` edge `0.1936` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.1602` n `31` status `ready` deltaP `25.2633` edge `0.1367` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.9842` n `36` status `ready` deltaP `29.7239` edge `0.0716` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7186` n `31` status `ready` deltaP `18.246` edge `0.1901` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3956` n `31` status `ready` deltaP `27.5202` edge `0.0407` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4637` n `36` status `ready` deltaP `11.5684` edge `0.077` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4334` n `36` status `ready` deltaP `16.6667` edge `0.0301` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2703` n `39` status `ready` deltaP `19.051` edge `0.013` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9745` n `39` status `ready` deltaP `16.6393` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9278` n `39` status `ready` deltaP `22.062` edge `-0.0019` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.3371` n `39` status `ready` deltaP `9.7229` edge `0.0041` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2749` n `36` status `ready` deltaP `-9.519` edge `0.1723` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.097` n `39` status `ready` deltaP `6.8676` edge `-0.0002` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
