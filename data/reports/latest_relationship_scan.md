# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T05:22:31.071272+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5321`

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

- `news_risk_high->unknown_4h` score `933.332` n `39` status `ready` deltaP `6.9418` edge `77.7386` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `512.8685` n `36` status `ready` deltaP `6.0659` edge `42.6986` maxDD `0.0`
- `market_context_high->unknown_1h` score `254.8706` n `37` status `ready` deltaP `6.2389` edge `21.2168` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `215.105` n `39` status `ready` deltaP `-1.6264` edge `17.946` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `48.7672` n `39` status `ready` deltaP `9.6346` edge `4.0168` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.3579` n `36` status `ready` deltaP `16.0697` edge `0.4887` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.9073` n `36` status `ready` deltaP `15.8771` edge `0.3279` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5378` n `36` status `ready` deltaP `22.1307` edge `0.1058` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.5182` n `36` status `ready` deltaP `22.1452` edge `0.0999` maxDD `-1.348`
- `market_context_high->crypto_alt_1h` score `2.4322` n `37` status `ready` deltaP `26.7236` edge `0.0456` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.977` n `36` status `ready` deltaP `23.368` edge `0.0335` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3497` n `37` status `ready` deltaP `16.0706` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1124` n `39` status `ready` deltaP `17.5266` edge `0.01` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.7604` n `37` status `ready` deltaP `5.6485` edge `0.058` maxDD `-0.2499`
- `market_context_high->equity_24h` score `0.7598` n `36` status `ready` deltaP `19.9066` edge `0.0158` maxDD `-5.1486`
- `news_risk_high->commodity_24h` score `0.7597` n `39` status `ready` deltaP `21.2905` edge `-0.0183` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.732` n `39` status `ready` deltaP `13.743` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2507` n `39` status `ready` deltaP `8.3756` edge `0.002` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1723` n `36` status `ready` deltaP `9.6331` edge `-0.0174` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.2371` n `37` status `ready` deltaP `-11.2187` edge `0.118` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
