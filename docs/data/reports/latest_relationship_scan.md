# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T15:52:41.649897+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5664`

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

- `news_risk_high->unknown_4h` score `967.9221` n `39` status `ready` deltaP `8.9236` edge `80.6079` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `609.6061` n `36` status `ready` deltaP `3.6458` edge `50.7762` maxDD `0.0`
- `news_risk_high->unknown_24h` score `311.8426` n `39` status `ready` deltaP `-4.0465` edge `26.0236` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.8113` n `36` status `ready` deltaP `5.9381` edge `22.0472` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `50.2743` n `39` status `ready` deltaP `9.7843` edge `4.1414` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2995` n `36` status `ready` deltaP `19.4444` edge `0.628` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.7323` n `36` status `ready` deltaP `12.6736` edge `0.418` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9434` n `36` status `ready` deltaP `29.8736` edge `0.0672` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8827` n `36` status `ready` deltaP `20.3125` edge `0.19` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7402` n `36` status `ready` deltaP `30.2083` edge `0.0515` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5583` n `36` status `ready` deltaP `21.7014` edge `0.1062` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.8196` n `36` status `ready` deltaP `15.9722` edge `0.087` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3543` n `36` status `ready` deltaP `16.0679` edge `0.0275` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2703` n `39` status `ready` deltaP `19.051` edge `0.013` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2553` n `36` status `ready` deltaP `10.044` edge `0.0698` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9039` n `39` status `ready` deltaP `15.8771` edge `0.0041` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7858` n `39` status `ready` deltaP `20.8467` edge `-0.012` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2756` n `39` status `ready` deltaP `8.8247` edge `0.0022` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2508` n `36` status `ready` deltaP `-9.3666` edge `0.1682` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.0384` n `39` status `ready` deltaP `5.3432` edge `-0.0074` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
