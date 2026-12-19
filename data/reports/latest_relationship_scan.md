# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T06:22:55.713566+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5289`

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

- `news_risk_high->unknown_4h` score `933.3308` n `39` status `ready` deltaP `6.9418` edge `77.7385` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `503.2949` n `36` status `ready` deltaP `6.0659` edge `41.9008` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.0398` n `37` status `ready` deltaP `6.0892` edge `21.2319` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `205.5314` n `39` status `ready` deltaP `-1.6264` edge `17.1482` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `48.9364` n `39` status `ready` deltaP `9.4849` edge `4.0319` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.1047` n `36` status `ready` deltaP `16.0697` edge `0.4676` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `3.5689` n `36` status `ready` deltaP `15.8771` edge `0.2997` maxDD `-6.9842`
- `market_context_high->commodity_24h` score `2.5893` n `36` status `ready` deltaP `22.8385` edge `0.1012` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.533` n `36` status `ready` deltaP `22.1307` edge `0.1054` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.3783` n `37` status `ready` deltaP `26.2745` edge `0.0441` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.9542` n `36` status `ready` deltaP `23.368` edge `0.0316` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3209` n `37` status `ready` deltaP `15.7712` edge `0.0267` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.0868` n `39` status `ready` deltaP `17.2217` edge `0.0099` maxDD `-0.0649`
- `news_risk_high->commodity_24h` score `0.8059` n `39` status `ready` deltaP `21.9838` edge `-0.017` maxDD `-0.4321`
- `market_context_high->commodity_4h` score `0.7726` n `37` status `ready` deltaP `5.801` edge `0.058` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.7076` n `39` status `ready` deltaP `13.4381` edge `0.004` maxDD `-0.1029`
- `market_context_high->equity_24h` score `0.4838` n `36` status `ready` deltaP `19.9066` edge `-0.0072` maxDD `-5.1486`
- `news_risk_high->metal_1h` score `0.2507` n `39` status `ready` deltaP `8.3756` edge `0.002` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1723` n `36` status `ready` deltaP `9.6331` edge `-0.0174` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.2158` n `37` status `ready` deltaP `-10.9139` edge `0.1187` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
