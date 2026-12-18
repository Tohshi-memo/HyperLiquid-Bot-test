# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T08:22:32.792127+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5579`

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

- `news_risk_high->unknown_4h` score `963.9018` n `39` status `ready` deltaP `5.8748` edge `80.2932` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `533.9905` n `31` status `ready` deltaP `3.6458` edge `44.4749` maxDD `0.0`
- `news_risk_high->unknown_24h` score `485.0314` n `39` status `ready` deltaP `-4.0465` edge `40.456` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `255.2679` n `36` status `ready` deltaP `4.4411` edge `21.2619` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `40.731` n `39` status `ready` deltaP `8.2873` edge `3.3561` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5127` n `31` status `ready` deltaP `19.5788` edge `0.7282` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1533` n `31` status `ready` deltaP `17.3219` edge `0.5589` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1659` n `31` status `ready` deltaP `35.4615` edge `0.2039` maxDD `-0.1186`
- `market_context_high->metal_24h` score `2.9692` n `31` status `ready` deltaP `23.7008` edge `0.1312` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.8152` n `36` status `ready` deltaP `28.9754` edge `0.0625` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7246` n `31` status `ready` deltaP `18.246` edge `0.1906` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.392` n `31` status `ready` deltaP `27.5202` edge `0.0404` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4635` n `36` status `ready` deltaP `11.416` edge `0.078` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.449` n `36` status `ready` deltaP `16.6667` edge `0.0314` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1902` n `39` status `ready` deltaP `18.2888` edge `0.0114` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1461` n `39` status `ready` deltaP `18.4686` edge `0.007` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0081` n `39` status `ready` deltaP `22.062` edge `0.0084` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.334` n `36` status `ready` deltaP `-8.7568` edge `0.1748` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2693` n `39` status `ready` deltaP `8.8247` edge `0.0014` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.0969` n `39` status `ready` deltaP `6.7152` edge `0.0008` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
