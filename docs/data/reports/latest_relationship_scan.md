# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T10:52:28.669989+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8808`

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

- `market_context_high->unknown_24h` score `1112.0313` n `30` status `ready` deltaP `4.1667` edge `92.6415` maxDD `0.0`
- `news_risk_high->unknown_4h` score `850.5196` n `39` status `ready` deltaP `4.8077` edge `70.8518` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.3811` n `39` status `ready` deltaP `-3.5256` edge `52.565` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `297.7388` n `33` status `ready` deltaP `9.4697` edge `24.7547` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.342` n `33` status `ready` deltaP `5.5072` edge `17.3443` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.7408` n `30` status `ready` deltaP `26.25` edge `1.1194` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.2832` n `30` status `ready` deltaP `24.3403` edge `0.9396` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.9169` n `30` status `ready` deltaP `23.7847` edge `0.4197` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.919` n `30` status `ready` deltaP `27.7431` edge `0.1834` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.8573` n `30` status `ready` deltaP `39.5833` edge `0.2657` maxDD `-2.1381`
- `news_risk_high->commodity_24h` score `3.234` n `39` status `ready` deltaP `33.1731` edge `0.2197` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1252` n `30` status `ready` deltaP `31.7361` edge `0.0734` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.5961` n `33` status `ready` deltaP `26.1704` edge `0.0649` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4971` n `39` status `ready` deltaP `19.9656` edge `0.0258` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2458` n `33` status `ready` deltaP `16.6852` edge `0.0888` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2374` n `39` status `ready` deltaP `19.5357` edge `0.0075` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0394` n `33` status `ready` deltaP `18.3134` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.636` n `33` status `ready` deltaP `11.8071` edge `0.0322` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3753` n `39` status `ready` deltaP `9.4591` edge `0.0182` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3192` n `39` status `ready` deltaP `9.1241` edge `0.0058` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
