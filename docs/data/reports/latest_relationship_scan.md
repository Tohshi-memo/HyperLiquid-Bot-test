# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T07:07:27.981170+00:00`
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

- `news_risk_high->unknown_4h` score `841.9736` n `39` status `ready` deltaP `4.1979` edge `70.1437` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `608.1286` n `39` status `ready` deltaP `-2.8312` edge `50.706` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `289.1928` n `33` status `ready` deltaP `8.8599` edge `24.0466` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.0246` n `33` status `ready` deltaP `4.609` edge `16.4905` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.6424` n `39` status `ready` deltaP `35.7773` edge `0.2547` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8166` n `33` status `ready` deltaP `27.5177` edge `0.0743` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4681` n `39` status `ready` deltaP `19.8132` edge `0.0244` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2642` n `39` status `ready` deltaP `19.8406` edge `0.0077` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.079` n `33` status `ready` deltaP `14.8559` edge `0.0796` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0394` n `33` status `ready` deltaP `18.3134` edge `0.0336` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6172` n `33` status `ready` deltaP `11.6547` edge `0.0308` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3177` n `39` status `ready` deltaP `9.1241` edge `0.0056` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2084` n `39` status `ready` deltaP `7.6298` edge `0.009` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1901` n `33` status `ready` deltaP `11.2159` edge `-0.0037` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1808` n `33` status `ready` deltaP `0.1679` edge `0.0229` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4379` n `33` status `ready` deltaP `-1.3655` edge `0.006` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5484` n `39` status `ready` deltaP `-7.3277` edge `0.0013` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6108` n `39` status `ready` deltaP `-6.1301` edge `0.0012` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.621` n `33` status `ready` deltaP `-3.797` edge `0.0011` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8471` n `39` status `ready` deltaP `-3.0977` edge `-0.002` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
