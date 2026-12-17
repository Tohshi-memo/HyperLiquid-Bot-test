# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T07:22:47.097265+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9082`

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

- `news_risk_high->unknown_4h` score `846.1148` n `39` status `ready` deltaP `4.1979` edge `70.4888` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `619.927` n `39` status `ready` deltaP `-2.8312` edge `51.6892` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `293.334` n `33` status `ready` deltaP `8.8599` edge `24.3917` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `202.8546` n `33` status `ready` deltaP `4.609` edge `16.893` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.6163` n `39` status `ready` deltaP `35.6037` edge `0.2525` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.813` n `33` status `ready` deltaP `27.5177` edge `0.074` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4523` n `39` status `ready` deltaP `19.6608` edge `0.0241` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2776` n `39` status `ready` deltaP `19.993` edge `0.0078` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.0797` n `33` status `ready` deltaP `14.8559` edge `0.0797` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0394` n `33` status `ready` deltaP `18.3134` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6069` n `33` status `ready` deltaP `11.5023` edge `0.0305` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3075` n `39` status `ready` deltaP `8.9744` edge `0.0053` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2092` n `39` status `ready` deltaP `7.6298` edge `0.0091` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1988` n `33` status `ready` deltaP `11.3683` edge `-0.0036` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1987` n `33` status `ready` deltaP `0.0182` edge `0.0224` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.448` n `33` status `ready` deltaP `-1.5152` edge `0.0057` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5484` n `39` status `ready` deltaP `-7.3277` edge `0.0013` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6108` n `39` status `ready` deltaP `-6.1301` edge `0.0012` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.621` n `33` status `ready` deltaP `-3.797` edge `0.0011` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8471` n `39` status `ready` deltaP `-3.0977` edge `-0.002` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
