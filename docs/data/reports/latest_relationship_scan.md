# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T23:52:30.828602+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.5116` n `39` status `ready` deltaP `4.1979` edge `65.8552` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `257.8978` n `39` status `ready` deltaP `-2.8312` edge `21.5201` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.7308` n `33` status `ready` deltaP `8.8599` edge `19.7581` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.2392` n `33` status `ready` deltaP `3.2617` edge `16.3507` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.3077` n `39` status `ready` deltaP `40.2912` edge `0.3099` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0121` n `33` status `ready` deltaP `28.1165` edge `0.0866` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.891` n `39` status `ready` deltaP `23.0144` edge `0.0383` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3549` n `33` status `ready` deltaP `18.362` edge `0.0916` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1498` n `39` status `ready` deltaP `18.621` edge `0.0063` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0869` n `33` status `ready` deltaP `18.7625` edge `0.0367` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.892` n `33` status `ready` deltaP `14.8559` edge `0.0447` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4843` n `39` status `ready` deltaP `11.1359` edge `0.021` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4182` n `39` status `ready` deltaP `10.3217` edge `0.0105` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1157` n `33` status `ready` deltaP `9.9963` edge `-0.0051` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0951` n `33` status `ready` deltaP `1.0661` edge `0.0399` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3374` n `33` status `ready` deltaP `-0.1679` edge `0.0109` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5008` n `39` status `ready` deltaP `-6.8786` edge `0.0044` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5969` n `33` status `ready` deltaP `-3.4976` edge `0.0022` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.6864` n `39` status `ready` deltaP `11.1633` edge `0.0147` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
