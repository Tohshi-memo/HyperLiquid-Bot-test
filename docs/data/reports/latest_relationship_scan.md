# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T17:22:51.823195+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9159`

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

- `news_risk_high->unknown_4h` score `786.0409` n `39` status `ready` deltaP `3.5882` edge `65.4867` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `233.6513` n `33` status `ready` deltaP `8.2502` edge `19.4222` maxDD `-0.1676`
- `market_context_high->unknown_1h` score `196.8633` n `33` status `ready` deltaP `2.9623` edge `16.4047` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `94.1343` n `39` status `ready` deltaP `-2.8312` edge `7.8731` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6` n `39` status `ready` deltaP `40.812` edge `0.3439` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0853` n `33` status `ready` deltaP `28.2662` edge `0.0917` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.0374` n `39` status `ready` deltaP `23.929` edge `0.0444` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5709` n `33` status `ready` deltaP `21.1059` edge `0.101` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1596` n `39` status `ready` deltaP `18.7735` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1453` n `33` status `ready` deltaP `19.6607` edge `0.0382` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.9872` n `33` status `ready` deltaP `15.7705` edge `0.0508` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.7003` n `39` status `ready` deltaP `13.8798` edge `0.0304` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.51` n `39` status `ready` deltaP `11.9684` edge `0.0113` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2358` n `33` status `ready` deltaP `2.2637` edge `0.0437` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.1221` n `33` status `ready` deltaP `10.1488` edge `-0.0053` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2455` n `33` status `ready` deltaP `1.4788` edge `0.0117` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3073` n `39` status `ready` deltaP `12.9925` edge `0.0511` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4424` n `39` status `ready` deltaP `-5.9804` edge `0.0059` maxDD `-0.1536`
- `market_context_high->equity_4h` score `-0.5236` n `33` status `ready` deltaP `-12.7033` edge `0.0946` maxDD `-1.4961`
- `market_context_high->index_1h` score `-0.5292` n `33` status `ready` deltaP `-2.3` edge `0.0029` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
