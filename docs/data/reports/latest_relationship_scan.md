# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T05:07:43.142010+00:00`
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

- `news_risk_high->unknown_4h` score `933.4772` n `39` status `ready` deltaP `6.9418` edge `77.7507` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `515.5109` n `36` status `ready` deltaP `6.0659` edge `42.9188` maxDD `0.0`
- `market_context_high->unknown_1h` score `256.0238` n `37` status `ready` deltaP `6.2389` edge `21.3129` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `217.7474` n `39` status `ready` deltaP `-1.6264` edge `18.1662` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.9204` n `39` status `ready` deltaP `9.6346` edge `4.1129` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.4359` n `36` status `ready` deltaP `16.0697` edge `0.4952` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.9985` n `36` status `ready` deltaP `15.8771` edge `0.3355` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5378` n `36` status `ready` deltaP `22.1307` edge `0.1058` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.5008` n `36` status `ready` deltaP `21.9719` edge `0.0996` maxDD `-1.348`
- `market_context_high->crypto_alt_1h` score `2.4562` n `37` status `ready` deltaP `26.8733` edge `0.0466` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.983` n `36` status `ready` deltaP `23.368` edge `0.034` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3485` n `37` status `ready` deltaP `16.0706` edge `0.027` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1258` n `39` status `ready` deltaP `17.679` edge `0.0101` maxDD `-0.0649`
- `market_context_high->equity_24h` score `0.827` n `36` status `ready` deltaP `19.9066` edge `0.0214` maxDD `-5.1486`
- `market_context_high->commodity_4h` score `0.7604` n `37` status `ready` deltaP `5.6485` edge `0.058` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.7484` n `39` status `ready` deltaP `21.1172` edge `-0.0186` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `0.7442` n `39` status `ready` deltaP `13.8954` edge `0.004` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.2429` n `39` status `ready` deltaP `8.2259` edge `0.002` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1723` n `36` status `ready` deltaP `9.6331` edge `-0.0174` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.2268` n `37` status `ready` deltaP `-11.0663` edge `0.1183` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
