# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T16:37:59.902828+00:00`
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

- `news_risk_high->unknown_4h` score `969.6945` n `39` status `ready` deltaP `8.9236` edge `80.7556` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `592.1953` n `36` status `ready` deltaP `3.6458` edge `49.3253` maxDD `0.0`
- `news_risk_high->unknown_24h` score `294.4318` n `39` status `ready` deltaP `-4.0465` edge `24.5727` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.6833` n `36` status `ready` deltaP `5.9381` edge `22.2032` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.1463` n `39` status `ready` deltaP `9.7843` edge `4.2974` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2923` n `36` status `ready` deltaP `19.4444` edge `0.6274` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.9112` n `36` status `ready` deltaP `13.0208` edge `0.4306` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9242` n `36` status `ready` deltaP `29.8736` edge `0.0656` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8376` n `36` status `ready` deltaP `20.1389` edge `0.1874` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.7028` n `36` status `ready` deltaP `29.8611` edge `0.0507` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.5077` n `36` status `ready` deltaP `21.3542` edge `0.1043` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.8876` n `36` status `ready` deltaP `16.493` edge `0.0892` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3591` n `36` status `ready` deltaP `16.0679` edge `0.0279` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.1971` n `36` status `ready` deltaP `9.5867` edge `0.068` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9221` n `39` status `ready` deltaP `16.0296` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7529` n `39` status `ready` deltaP `20.4995` edge `-0.0139` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2585` n `39` status `ready` deltaP `8.5253` edge `0.002` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.1662` n `36` status `ready` deltaP `-9.8239` edge `0.1604` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.0762` n `39` status `ready` deltaP `4.8859` edge `-0.0092` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
