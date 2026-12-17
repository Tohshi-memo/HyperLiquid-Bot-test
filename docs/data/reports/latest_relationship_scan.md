# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T01:37:32.253636+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8966`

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

- `news_risk_high->unknown_4h` score `790.382` n `39` status `ready` deltaP `4.1979` edge `65.8444` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `341.8366` n `39` status `ready` deltaP `-2.8312` edge `28.515` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.6012` n `33` status `ready` deltaP `8.8599` edge `19.7473` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.5152` n `33` status `ready` deltaP `3.2617` edge `16.3737` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.1646` n `39` status `ready` deltaP `39.2495` edge `0.2985` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8227` n `33` status `ready` deltaP `27.2183` edge `0.0768` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7734` n `39` status `ready` deltaP `22.0998` edge `0.0346` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2917` n `33` status `ready` deltaP `17.4474` edge `0.0896` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2046` n `39` status `ready` deltaP `19.2308` edge `0.0068` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0526` n `33` status `ready` deltaP `18.3134` edge `0.0353` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8156` n `33` status `ready` deltaP `13.9413` edge `0.041` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4212` n `39` status `ready` deltaP `10.2213` edge `0.019` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3636` n `39` status `ready` deltaP `9.8726` edge `0.0065` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1513` n `33` status `ready` deltaP `10.6061` edge `-0.0046` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1028` n `33` status `ready` deltaP `0.617` edge `0.0264` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.392` n `33` status `ready` deltaP `-0.617` edge `0.0069` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5351` n `39` status `ready` deltaP `-7.3277` edge `0.003` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.621` n `39` status `ready` deltaP `-6.2798` edge `0.0009` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.621` n `33` status `ready` deltaP `-3.797` edge `0.0011` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8471` n `39` status `ready` deltaP `-3.0977` edge `-0.002` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
