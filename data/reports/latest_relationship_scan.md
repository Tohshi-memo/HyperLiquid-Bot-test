# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T11:22:31.657010+00:00`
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

- `market_context_high->unknown_24h` score `1048.3772` n `31` status `ready` deltaP `3.8194` edge `87.3393` maxDD `0.0`
- `news_risk_high->unknown_4h` score `850.5074` n `39` status `ready` deltaP `4.6553` edge `70.8518` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `630.2225` n `39` status `ready` deltaP `-3.8729` edge `52.5541` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `297.7266` n `33` status `ready` deltaP `9.3173` edge `24.7547` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `208.3504` n `33` status `ready` deltaP `5.5072` edge `17.345` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.5476` n `31` status `ready` deltaP `26.8705` edge `1.1825` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.3216` n `31` status `ready` deltaP `24.9608` edge `1.022` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.2413` n `31` status `ready` deltaP `23.9752` edge `0.5288` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.1048` n `31` status `ready` deltaP `28.041` edge `0.1969` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0396` n `31` status `ready` deltaP `39.7738` edge `0.2878` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2571` n `31` status `ready` deltaP `32.0341` edge `0.0824` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.1739` n `39` status `ready` deltaP `32.8259` edge `0.2143` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5973` n `33` status `ready` deltaP `26.1704` edge `0.065` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.5081` n `39` status `ready` deltaP `20.1181` edge `0.0257` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2591` n `33` status `ready` deltaP `16.6852` edge `0.0905` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2082` n `39` status `ready` deltaP `19.2308` edge `0.0071` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0409` n `33` status `ready` deltaP `18.3134` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6432` n `33` status `ready` deltaP `11.9596` edge `0.0321` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3886` n `39` status `ready` deltaP `9.4591` edge `0.0199` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3371` n `39` status `ready` deltaP `9.4235` edge `0.0061` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
