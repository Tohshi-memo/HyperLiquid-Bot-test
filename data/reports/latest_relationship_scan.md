# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T09:07:31.986443+00:00`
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

- `news_risk_high->unknown_4h` score `965.0598` n `39` status `ready` deltaP `5.8748` edge `80.3897` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `516.5545` n `31` status `ready` deltaP `3.6458` edge `43.0219` maxDD `0.0`
- `news_risk_high->unknown_24h` score `467.5954` n `39` status `ready` deltaP `-4.0465` edge `39.003` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `256.3731` n `36` status `ready` deltaP `4.7405` edge `21.352` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `41.8361` n `39` status `ready` deltaP `8.5867` edge `3.4462` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5139` n `31` status `ready` deltaP `19.5788` edge `0.7283` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.303` n `31` status `ready` deltaP `17.8427` edge `0.5679` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.1311` n `31` status `ready` deltaP `35.4615` edge `0.201` maxDD `-0.1186`
- `market_context_high->metal_24h` score `3.0276` n `31` status `ready` deltaP `24.2216` edge `0.1326` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.8763` n `36` status `ready` deltaP `29.2748` edge `0.0656` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.769` n `31` status `ready` deltaP `18.246` edge `0.1943` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.398` n `31` status `ready` deltaP `27.5202` edge `0.0409` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.4945` n `36` status `ready` deltaP `17.1158` edge `0.0322` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4817` n `36` status `ready` deltaP `11.5684` edge `0.0785` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.229` n `39` status `ready` deltaP `18.5937` edge `0.0126` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1193` n `39` status `ready` deltaP `18.1637` edge `0.0068` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.9855` n `39` status `ready` deltaP `22.062` edge `0.0055` maxDD `-0.4321`
- `market_context_high->equity_4h` score `0.387` n `36` status `ready` deltaP `-8.7568` edge `0.1816` maxDD `-1.2215`
- `news_risk_high->metal_1h` score `0.2919` n `39` status `ready` deltaP `9.1241` edge `0.0023` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1087` n `39` status `ready` deltaP `6.8676` edge `0.0013` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
