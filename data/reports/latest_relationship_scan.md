# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T05:37:31.062573+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9158`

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

- `news_risk_high->unknown_4h` score `818.3237` n `39` status `ready` deltaP `3.8931` edge `68.1749` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `534.6322` n `39` status `ready` deltaP `-2.8312` edge `44.5813` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `265.5429` n `33` status `ready` deltaP `8.5551` edge `22.0778` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.2878` n `33` status `ready` deltaP `4.3096` edge `16.4311` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.8058` n `39` status `ready` deltaP `36.8189` edge `0.2687` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7651` n `33` status `ready` deltaP `27.0686` edge `0.073` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.5785` n `39` status `ready` deltaP `20.7278` edge `0.0275` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2606` n `39` status `ready` deltaP `19.8406` edge `0.0074` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1113` n `33` status `ready` deltaP `15.3132` edge `0.0807` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0417` n `33` status `ready` deltaP `18.3134` edge `0.0339` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6889` n `33` status `ready` deltaP `12.5693` edge `0.0339` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.348` n `39` status `ready` deltaP `9.5732` edge `0.0065` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2408` n `39` status `ready` deltaP `8.0871` edge `0.0101` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1877` n `33` status `ready` deltaP `11.2159` edge `-0.004` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.176` n `33` status `ready` deltaP `0.1679` edge `0.0233` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4075` n `33` status `ready` deltaP `-0.9164` edge `0.0069` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.546` n `39` status `ready` deltaP `-7.3277` edge `0.0016` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6038` n `39` status `ready` deltaP `-5.9804` edge `0.0011` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6125` n `33` status `ready` deltaP `-3.6473` edge `0.0012` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8339` n `39` status `ready` deltaP `-2.948` edge `-0.0019` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
