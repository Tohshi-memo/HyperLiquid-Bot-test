# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T12:37:35.920816+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5584`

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

- `news_risk_high->unknown_4h` score `967.3142` n `39` status `ready` deltaP `7.3992` edge `80.5674` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `544.6609` n `33` status `ready` deltaP `3.6458` edge `45.3641` maxDD `0.0`
- `news_risk_high->unknown_24h` score `387.055` n `39` status `ready` deltaP `-4.0465` edge `32.2913` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `264.2029` n `36` status `ready` deltaP `5.7884` edge `21.9975` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `49.666` n `39` status `ready` deltaP `9.6346` edge `4.0917` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.0407` n `33` status `ready` deltaP `19.9495` edge `0.6864` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.4093` n `33` status `ready` deltaP `15.9723` edge `0.5059` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `4.183` n `33` status `ready` deltaP `29.9874` edge `0.1623` maxDD `-0.4239`
- `market_context_high->crypto_alt_1h` score `3.019` n `36` status `ready` deltaP `30.0233` edge `0.0725` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.8453` n `33` status `ready` deltaP `19.0499` edge `0.1953` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.5494` n `33` status `ready` deltaP `28.6932` edge `0.0457` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.51` n `33` status `ready` deltaP `20.3757` edge `0.1151` maxDD `-1.6753`
- `market_context_high->commodity_1h` score `1.4586` n `36` status `ready` deltaP `16.8164` edge `0.0312` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.4565` n `36` status `ready` deltaP `11.5684` edge `0.0764` maxDD `-0.2387`
- `news_risk_high->metal_4h` score `1.2535` n `39` status `ready` deltaP `19.051` edge `0.0116` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.9192` n `39` status `ready` deltaP `22.062` edge `-0.003` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.9161` n `39` status `ready` deltaP `16.0296` edge `0.0041` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.3075` n `39` status `ready` deltaP `9.2738` edge `0.0033` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.2247` n `36` status `ready` deltaP `-9.8239` edge `0.1679` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `0.0924` n `39` status `ready` deltaP `6.8676` edge `-0.0008` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
